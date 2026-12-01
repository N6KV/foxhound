# Synapse – Analyse und Lösungswege

Stand: 2026-12-01. Gemessen auf einem PC mit RTX 4060 8 GB an **PCIe 3.0 x8**
(ASRock B450), Ryzen 7 5800X, 32 GB DDR4, Series-S-Profil, Resizable BAR an.
Die Zahlen stammen aus der Frame-Zeile des Logs (`log=info`) und dem Fenstertitel.

## Wo ein Frame heute bleibt

Gameplay am Wasser, ca. 110 ms pro Frame (8–9 fps):

| Teil | Zeit | Menge |
|---|---|---|
| Vorbereiten auf der CPU (der eine Thread, der alles einreicht) | 75–95 ms | – |
| davon: geänderte Spieldaten zur Karte schicken („copies“) | 40–50 ms | 95–110 MB |
| davon: Texturen | 3–8 ms | 20–45 MB |
| GPU-Ergebnisse zurück in den Spielspeicher („copying back“) | 20–28 ms | 22 MB |
| Arbeit der GPU selbst | 10–21 ms | – |

Die Grafikkarte ist nicht der Engpass. Der Engpass ist das **Bewegen von Daten**
zwischen Spielspeicher (so wie die Konsole ihn hat) und Grafikkarte, über einen
Bus mit ~7 GB/s.

Hintergrund: Auf der Konsole teilen CPU und GPU denselben Speicher. Auf dem PC
nicht. Alles, was die eine Seite schreibt und die andere liest, muss bemerkt und
kopiert werden. Jeder große Kostenblock ist einer von vier: Schreiben des Spiels
bemerken, Schreiben der Shader bemerken, bewegen, warten (siehe `docs/findings.md`).

## Was bisher gemacht ist (Branch `synapse`)

| Änderung | Wirkung |
|---|---|
| Spielpuffer und „Windows“ (Vertex-, Index-, Konstantendaten) auf 8-GB-Karten in den VRAM | 3 → 7 fps |
| Resizable BAR: Windows und Sendepuffer im VRAM, den die CPU direkt beschreibt | 7 → 8–9 fps |
| Pipelines vorkompilieren mit allen Threads bis auf zwei | ~35 % schneller |
| Nach „Skip“ läuft das Kompilieren im Hintergrund weiter | Cache wächst mit jeder Sitzung |
| RAM-Drossel greift erst bei 2,5 GB frei statt 3 GB, endet bei 3,5 statt 5 | weniger gedrosseltes Nachladen |

Verworfen: `VICTORY_WC_BAR=1` (9–11 fps, aber springende Helligkeit von Frame zu Frame),
DLSS auf dem Series-S-Profil (Streamline: Ausgabegröße 0×0, schwarzes Bild),
`textures=ondemand` und `VICTORY_TEXTURES_IN_PC=0` (schwarzes Bild).

## Lösungswege, nach erwartetem Gewinn

### 1. Nur senden, was sich wirklich geändert hat (größter Hebel)

**Befund.** Die Schreibüberwachung des Spielspeichers arbeitet mit 64-KiB-Seiten
(`watch.rs`: `PAGE = 64 << 10`). `Shadow::copy` (`shadow.rs`) kopiert jede gemeldete
Seite aus dem Spielspeicher in die CPU-Seite der Kopie und meldet **die ganze Seite**
als geändert (`card_changed(from, to)`). Ändert das Spiel ein Byte, gehen 64 KiB über
den Bus. Nur `take_landed` vergleicht, und auch nur in 4-KiB-Stücken und nur für
Seiten, die das Zurückschreiben berührt hat.

**Lösung.** Vergleichen und Kopieren in einem Durchgang: Beim Kopieren von Spielspeicher
in die CPU-Seite werden alte und neue Bytes in Stücken von 256 Byte verglichen (AVX2,
32 Byte pro Schritt). Nur Stücke, die sich unterscheiden, werden kopiert und als geändert
gemeldet, zusammenhängende Stücke als ein Lauf. Lesen aus dem RAM kostet ~20–40 GB/s,
der Bus schafft ~7. Auf einem schmalen Bus gewinnt jedes Byte, das nicht gesendet wird.

**Erwartung.** Spiele schreiben pro Frame meist kleine Teile großer Puffer (Konstanten,
Instanzdaten). Werden aus 100 MB 20–30 MB, sinken „copies“ grob von 45 auf 15 ms.
Das muss gemessen werden.

**Risiko.** Gering: Die CPU-Seite ist die Referenz, gegen die verglichen wird, und sie
liegt im normalen RAM. Mit Schalter (`VICTORY_SEND_DIFF=0` als Rückweg) und Unit-Tests
für Grenzfälle (Seitenränder, Stückränder, Läufe).

### 2. Zurückkopieren mit AVX2 statt Byte für Byte

**Befund.** `Shadow::card_merge` mischt GPU-Ergebnisse Byte für Byte in den Spielspeicher
(`(*t & !wrote) | (*g & wrote)` in einer Schleife). 20–28 ms für 22 MB sind ~1 GB/s,
also deutlich unter dem, was RAM und Bus können.

**Lösung.** Dieselbe Logik in 32-Byte-Blöcken: `vpcmpeqb` (gpu ≠ alt), `vpblendvb`.
Ganze Blöcke ohne Änderung überspringen. Erwartet: aus ~20 ms werden wenige ms.

### 3. Pipelines: weniger Ruckler beim ersten Besuch einer Szene

**Befund.** Die Einbrüche auf 3 fps fallen mit „400–500 being made“ zusammen. Der Treiber
kompiliert dann Pipelines, die noch nicht im Cache sind.

**Lösungen.**
- Hintergrund-Kompilieren nach Szenen-Nähe ordnen statt nach Schlüssel: Pipelines, deren
  Shader in denselben Archiven liegen wie die schon benutzten, zuerst.
- Bei der ersten Benutzung im Spiel die Pipeline mit niedriger Priorität bauen und die
  Draws so lange weglassen (das tut `VICTORY_SHOW_NEW_LATER` schon). Dazu den Hintergrund-
  Compiler pausieren, solange das Spiel selbst kompiliert, damit die beiden sich nicht
  die Kerne teilen.
- Nach einem Treiber-Update meldet der Launcher klar, dass einmal neu kompiliert wird,
  und wie lange es dauert.

### 4. Der einreichende Thread

**Befund.** Ein Thread bereitet alles vor. Laut `docs/findings.md` sind die Hilfsthreads
für die Übersetzung der Befehlslisten zu ~90 % untätig.

**Lösungen.**
- Den einreichenden Thread fest an einen physischen Kern binden und die Hilfsthreads auf
  die anderen legen (SMT-Geschwister frei lassen). Auf einem 8-Kerner mit einem CCD
  erwartet: 5–10 %.
- Die Erkennung geänderter Bereiche (`card_dirty`) und das Kopieren für die nächste
  Einreichung beginnen, während die jetzige noch gesendet wird (in `findings.md` als
  nächster Schritt genannt).

### 5. Speicher (32-GB-PCs)

**Befund.** Mit 32 GB RAM bleiben im Spiel 2,5–3 GB frei. Dann wird das Nachladen von
Texturen gedrosselt, und es kommt zu Pop-in. Laut `findings.md` belegen die Allokatoren
der Befehlslisten ~9 GB, Windows ~7 GB, Upload-Puffer ~4 GB.

**Lösungen.**
- Allokatoren der Befehlslisten nach Gebrauch zurückgeben statt sie zu horten (Obergrenze
  pro Größe).
- Mit Resizable BAR liegen Windows im VRAM. Ihre CPU-Seite im RAM wird dann nicht mehr
  gebraucht und kann freigegeben werden.

### 6. Kleinere Punkte

- **DLSS auf dem Series-S-Profil reparieren**: Streamline bekommt eine Ausgabegröße von 0×0
  (`getOptimalSettings`). Hilft erst, wenn die GPU wieder der Engpass ist.
- **Launcher erkennt den Bus**: PCIe-Generation und -Breite sowie Resizable BAR anzeigen
  und daraus Empfehlungen ableiten, statt nur nach VRAM zu gehen.
- **Einblendung im Spiel**: die Frame-Zeile des Logs (CPU, Kopien, GPU) als kleines Overlay,
  damit Spieler sehen, was sie bremst.

## Reihenfolge

1. Senden nur der Änderungen (1), messen.
2. Zurückkopieren mit AVX2 (2), messen.
3. Thread-Bindung (4), messen.
4. Speicher (5).
5. Pipelines (3) und die kleineren Punkte.

Jeder Schritt bekommt einen Schalter für den alten Weg, Unit-Tests und eine Messung
vorher/nachher auf dem 8-GB-PC. Die Ergebnisse kommen in die Commit-Nachricht.
