# Synapse: analysis and roadmap

As of 2026-12-01. Measured on a PC with an RTX 4060 8 GB on **PCIe 3.0 x8**
(B450 board), Ryzen 7 5800X, 32 GB DDR4, Series S profile, resizable BAR on.
Numbers come from the frame line of the log (`log=info`) and the window title.

## Where a frame goes today

Outdoor gameplay, about 110 ms a frame (8-9 fps):

| Part | Time | Amount |
|---|---|---|
| Preparing on the CPU (the one thread that submits everything) | 75-95 ms | - |
| of which: refreshing host copies of title memory ("copies") | 40-55 ms | ~100 MB counted, ~400 MB read |
| of which: asking the write watch | 13-15 ms | - |
| of which: planning steps done on the card | 9-14 ms | - |
| of which: textures | 3-8 ms | 20-45 MB |
| Shader results merged back into title memory ("copying back", another thread) | 20-28 ms | 22 MB |
| The GPU's own work | 10-21 ms | - |

The GPU is not the limit outdoors. The limit is **moving data** between title
memory (as the console has it) and the card, and the one thread that does it.
Indoor scenes with mirrors can be GPU-bound instead (300 ms on the GPU seen).

Background: on the console the CPU and the GPU share one memory. On a PC they do
not, so everything one side writes and the other reads must be noticed and copied.
Every large cost is one of four: noticing the title's writes, noticing shader
writes, moving bytes, and waiting (see `docs/findings.md`).

## Done so far (branch `synapse`)

| Change | Effect |
|---|---|
| Title buffers and windows (vertex, index, constant data) kept in VRAM on 8 GB cards | 3 -> 7 fps |
| Resizable BAR: windows and send buffers in card memory the CPU writes directly | 7 -> 8-9 fps |
| Pipeline pre-compiling uses all threads but two | ~35% faster |
| Only pipelines earlier runs used are compiled before the start; the rest in the background | start in seconds instead of hours |
| Host memory pressure starts at 2.5 GB free (was 3) and ends at 3.5 (was 5) | less throttled streaming |
| `VICTORY_SEND_DIFF=1` (opt-in): only changed 256-byte pieces go up | 90% less sent, no fps change with a BAR |

Rejected: `VICTORY_WC_BAR=1` (9-11 fps, but lighting jumps frame to frame),
DLSS on the Series S profile (Streamline reports an output size of 0x0, black picture),
`textures=ondemand` and `VICTORY_TEXTURES_IN_PC=0` (black picture).

## Next steps, by expected gain

### 1. More threads for refreshes (measured, small change)

`VICTORY_WIDE_THREADS=10` (default: 3/8 of logical CPUs, 6 on 16) cut refreshes from
50-55 to 37-41 ms a frame. Needs an A/B at a fixed spot before it becomes the default,
and a check that the title's own threads do not starve.

### 2. Merge shader results with SIMD

`Shadow::card_merge` merges byte by byte (`(t & !wrote) | (g & wrote)` in a loop):
20-28 ms for 22 MB is about 1 GB/s. The same logic in 32-byte blocks (compare,
blend, skip unchanged blocks) should take a few ms.

### 3. Fewer bytes refreshed

The write watch knows 4 KiB pages; a refresh reads each written page whole (~400 MB
a frame) while only ~40 MB actually change. Ideas: compare in place without the
staging copy (fault-safe compare-and-store like `safecopy`'s dword store), or keep a
per-page hash to skip pages the title rewrote with the same bytes.

### 4. Pin the submitting thread

Pin the submitting thread to one physical core and keep helpers off its SMT sibling.
Expected 5-10% on an 8-core CPU.

### 5. Memory on 32 GB PCs

With 32 GB of RAM about 2.5-3 GB stay free in play. Command list allocators (~9 GB),
windows (~7 GB) and upload buffers (~4 GB) are the big users (`findings.md`). Give
allocators back past a cap; with a BAR, windows live in VRAM and their PC-side copy
can be freed.

### 6. Smaller items

- Fix DLSS on the Series S profile (output size 0x0 in `getOptimalSettings`).
- Launcher detects the bus (PCIe generation and width, resizable BAR) and recommends
  settings from it, not from VRAM alone.
- An in-game overlay of the frame line (CPU, copies, GPU), so players see what limits them.

## Method

Every step gets a switch for the old path, unit tests, and a before/after measurement
at the same spot in the game. Results go into the commit message.
