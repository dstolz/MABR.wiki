# 📊 Viewing Your Data

> **Track:** 🧑‍🔬 End user · The three viewers: watching a run live, comparing finished conditions, and measuring waves I–V.

MABR opens its two acquisition viewers automatically at Start and lays them out beside the main window. Where you drag them is remembered across sessions. The toolbar buttons raise them; a closed window is rebuilt on demand without losing anything.

## Live Plot 📈

The condition being recorded *right now*:

![The Live Plot](images/live-plot.png)

**Latest sweep** (top, its own axes) — the most recent single sweep, always autoscaled. This is your electrode monitor: railing, flat, or 60 Hz-dominated means the preparation needs attention. It turns **red** when that sweep was rejected as artifact, and a red `N rejected (x%)` tally sits in the corner while rejections are happening. The title names the condition and sweep count.

**Running means** (below) — one average per stimulus the current run is presenting, built from the sweeps that passed the artifact criterion. Early on it is noise; then the time-locked response emerges as the background flattens. A blocked run shows one mean; an interleaved run shows one per condition, so an intermixed session stays legible while it runs.

**Correlation bar** — response reproducibility on a 0–1 scale with your threshold marked; when it reaches the mark, the correlation stopping rule fires.

**The control strip** (bottom):

| Control | Choices |
| --- | --- |
| **Means** | *Overlaid* — all averages on one axes (direct comparison) · *Separate* — one titled panel each (many conditions, or wildly different sizes) |
| **Time (ms)** | Displayed window, default −2 to 10; negative time is the pre-onset baseline — what "no response" looks like today. Clamped to what was recorded |
| **Amplitude** | *Auto (each)* — every mean to its own peak · *Auto (shared)* — one scale for all (the only way an amplitude difference between conditions is visible) · *Manual* — pin to a ± value so nothing moves between refreshes |

The caption under the latest sweep names the filter chain in force, so a filtered view is never mistaken for the raw signal. The plot refreshes ~20 times a second and resets at each new condition.

## Trace Organizer 📚

Every finished condition, stacked on one time axis — the way you read a level series:

![The Trace Organizer](images/trace-organizer.png)

Leave it open during a run and it fills in by itself as each block completes, without stealing focus. Each trace is the condition's mean (artifact-flagged sweeps excluded), labelled with its stimulus ID; a per-trace gain multiplier is advertised on the label (`x4`) when not 1×.

Everything is reachable three ways — menu bar, right-click, keyboard (`F1` for the full list):

| Key | Action |
| --- | --- |
| `Up` / `Down` | Amplitude of the selection (or all, when nothing is selected) |
| `Shift+Up` / `Shift+Down` | Stack spacing |
| `Ctrl+Up` / `Ctrl+Down` | Move the selected trace up/down the stack |
| `0` / `n` / `r` | Reset gain · per-trace vs. common normalization · restack evenly |
| `p` / `c` | Mark peaks · clear markers |
| `i` | Inspect the selected trace (same as double-click) |
| `h` / `Delete` | Hide · remove selection |
| `Ctrl+S` / `Ctrl+O` | Save · load the view |

**Save/load** writes a `.torg` file holding the waveforms *and* the complete display state — gains, order, colors, markers, spacing — so a figure you laid out is recovered exactly. Markers are stored as sample indices, so they survive rescaling.

Drag a trace vertically to reorder; drop where you want it. Reading a level series: amplitude shrinks and peaks shift later as level falls; the lowest level with a repeatable waveform is the visual threshold. For an objective threshold, use the offline pipeline ([[Analyzing Your Data]]).

## Trace Inspector 🔬

**Double-click a trace** (or `i`) to measure it. The stack normalizes every trace to one shared scale — right for reading a series, useless for measuring — so measurement happens here, one trace, full size, in microvolts:

![The Trace Inspector](images/trace-inspector.png)

**Waves are table rows**: a name, a search window in ms after onset, and Peak or Trough. Waves I–V come pre-filled; your edited windows are remembered for next time.

- **Opening auto-detects** whatever is not yet placed — you see picks immediately, and nothing you placed earlier is ever silently recomputed.
- **Auto-detect** (`a`) recomputes *every* enabled wave — how you re-find one after widening its window. Detection ranks candidates by prominence; a window with no turning point still reports its best sample, so a wrong window is visible rather than blank.
- **Click** the trace with a row selected to place that wave (snaps to the nearest peak within the Snap distance); **drag** a marker freely — it may leave its window, which is a search hint, not a cage; nudge with `Left`/`Right` (`Shift` = ×10). `Delete` clears the selected wave.
- **Smooth** averages the view *and* the detection together (picking off one signal while showing another is how numbers go quietly wrong), with the raw trace still drawn underneath. Nothing smoothed is ever stored.

The table shows latency and amplitude per wave; the summary underneath gives interpeak intervals (I–III, III–V, I–V). **Copy table** → clipboard for your spreadsheet.

**Apply & Close** writes the markers back onto the organizer trace (saved with the `.torg` view); **Cancel** writes nothing. Re-opening a marked trace seeds the table from its markers, so a second pass edits the first.

## Stimulus Viewer 🔊

Not a data viewer, but the third window: the loudspeaker toolbar button inspects the *loaded bank* — per-entry waveform, magnitude spectrum, and parameters, with overlays sharing one 0 dB reference. See [[Designing Stimuli]].

---

⬅️ [[Running an Experiment]] · ➡️ **Next:** [[Analyzing Your Data]]
