# 🛠️ Developer Guide

> **Track:** 🛠️ Developer · The map of the developer pages, the layout of the code, and the rules the design is built on.

## The developer track

| Page | Covers |
| --- | --- |
| [[Architecture]] | The shape of the system: the processes, the boundaries, program flow |
| [[Acquisition Engine]] | The acquisition worker, ring buffer, command/state protocol, lifecycle, Test Mode and stimulation-only streaming |
| [[Compute Workers]] | `mabr.compute.Pipeline`, the optional DSP and metrics workers, the publish buffers, the watchdog |
| [[Stimulus Pipeline]] | The `StimulusSet` contract, the stimgen bridge, `Schedule` and `PlayPlan` internals, presentation strategies |
| [[Data Model and File Formats]] | `Recording`/`Block`/`Session`/`SessionNotes`, and the `.abr`/`.stimlog`/`.notes`/`.torg`/`.mabrcfg` formats |
| [[Extending MABR]] | Supplying stimuli, custom presentation strategies, custom advance criteria, custom online metrics, alternative front ends |
| [[Verification Suite]] | The hardware-free tests, the TestRunner window, and the rig diagnostics |
| [[Class Reference]] | One page per class, with diagrams and members |

## Lay of the land 🗺️

Everything lives in the **`+mabr`** package namespace. There is no build system; `MABR.m` genpath-adds the tree (every subfolder except `.git`, which picks up both submodules) and opens `mabr.ui.App`. The source is on the [`master` branch](https://github.com/dstolz/MABR/tree/master).

| Where | What |
| --- | --- |
| `+mabr/+acq/` | Acquisition engine: `Engine`, `worker_loop`, `RingBuffer`, `Cmd`/`State` enums |
| `+mabr/+compute/` | The signal processing between the ring buffer and everything that looks at it (`Pipeline`), and the two optional workers that run it: `ComputeEngine`, `compute_loop`, the `PublishBuffer` family, `ConditionStore`, `evaluateJobs` — see [[Compute Workers]] |
| `+mabr/+data/` | Data model + IO: `Recording`, `Block`, `Session`, `SessionNotes`, `io` |
| `+mabr/+stim/` | Stimulus boundary: `StimulusSet`, `fromStimgen`, `Schedule`, `PlayPlan`, `CalibrationAdapter`, `+advance/` criteria, `+strategy/` custom presentation strategies |
| `+mabr/+metrics/` | Small pure tested functions: onsets, sweep extraction, correlations, SNR, peaks, error bands, the alignment report — plus `+online/`, the per-condition metrics the online analysis window plots |
| `+mabr/+ui/` | GUI: `App`, `AcqController`, `LivePlot`, `MetricPlot`, `ProgressMonitor`, `TraceOrganizer`, `TraceInspector`, `Notes`, dialogs, `TestRunner` |
| `+mabr/+log/` | The seam to **granary**, the logger: `vprintf` (the facade every call site uses), `configure`, `logFile`, `StimgenLogSink` |
| `+mabr/+analysis/` | The object-oriented offline analysis classes (`Session`, `Filter`, `Artifacts`, `PermTest`, `Threshold`, `Plot`, `Progress`) — see [[Offline Analysis Classes]] |
| `+mabr/` (root) | The five top-level **value objects** (below), plus `mabr.pool` / `mabr.shutdownPool` |
| `tests/` | The verification scripts and the `+mabrtest` helpers (`FakeController`, `GrowingRing`) — see [[Verification Suite]] |
| `abr_analysis/` | The separate function-based offline pipeline — **unchanged by the rewrite, leave it alone** |
| `external/granary` | **Required** GPL-3.0 submodule: the logger |
| `external/stimgen` | **Optional** GPL-3.0 submodule: calibrated stimuli and the calibration front end |

Clone with `--recurse-submodules`, or run `git submodule update --init` afterwards. MABR itself is proprietary; a submodule stores only a commit pointer, so no GPL source enters the tree.

### The two submodules are not equally optional

- **granary** (`external/granary`) is the toolbox's only logger — every command-window message and every line in `.error_logs/` goes through it. It is deliberately **not fatal** when absent: `mabr.log.vprintf` falls back to console-only printing and says so once, because a logger that threw would take down the app at startup and make the error about the missing logger unloggable. But a clone without it loses the daily file that explains a failure, which is why `verify_logging` does **not** skip without it. Gated on `mabr.log.granaryAvailable`.
- **stimgen** (`external/stimgen`) is optional at runtime. MABR launches, acquires, and passes its suite without it; everything that needs it is gated on `mabr.stim.stimgenAvailable`, and `verify_stimgen_import` skips and passes.

### The five top-level value objects

Plain value classes at the package root; nothing inherits from any of them:

- **[[mabr.Config|mabr.Config-Class-Reference]]** — the streaming constants (`frameLength` 1024, `maxInputBufferLength` 2²⁶, the compute publish-buffer sizes) and runtime paths. `DACSampleRate` is the one thing on it that is not a constant: `mabr.Config(fs)` builds one at a rate other than the 192 kHz `DefaultDACSampleRate`, and the property is **immutable** — changing a rig's rate means building a new Config and handing it out, never mutating one copy while the rest believe another clock. **`ADCSampleRate` is derived**, not chosen: `decimationFor` picks the integer stride landing closest to `ADCTargetRate` (12 kHz), so 192/96/48 kHz all give exactly 12 kHz while the 44.1 kHz family gives 11.025 kHz. Deliberately **not a superclass**.
- **[[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]]** — the rejection criterion (`none`/`voltage`/`rms`), thresholds in volts (defaults ±100 mV peak, 30 mV RMS), and `Repeat`.
- **[[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]]** — the display chain: high pass (10 Hz) / low pass (3000 Hz) / notch (60 Hz) switches plus a shared Butterworth order clamped to `[2 8]`. `design(Fs)` caches the chain; `apply` is zero-phase (`filtfilt` ⇒ realized response is |H|², corners at −6 dB, which is what `response()` reports). An undesigned policy passes input through — the same opt-in rule `Recording` follows.
- **[[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]]** — device, `[signal timing]` channel maps, calibration `MicChannel`, `SampleRate` (the setting with the longest reach; `config()` is the one place it becomes a Config), `AmplifierGain`, and the two modes `Testing` (**Test Mode**, default on) and `StimulationOnly`.
- **[[mabr.ViewPolicy|mabr.ViewPolicy-Class-Reference]]** — which viewer windows open by themselves at Start (defaults: the live view and the trace organizer).

All five share the same persistence pattern: `loadPrefs`/`savePrefs` (MATLAB prefs group `MABR`, the "last used" memory) and `toStruct`/`fromStruct` (**plain structs** for the `.mabrcfg` configuration file and the `LastSession` recall — never classdef objects, so a snapshot saved by one version keeps loading after a class gains or loses a property; restoration is defensive, field by field).

### Two package functions

- **`mabr.pool(minWorkers)`** — the parallel pool MABR's workers run on, made the right size *before* the first worker launches. A pool cannot be resized once the acquisition loop is on it (that loop never returns), so `App.ensureController` calls it — 3 workers with the compute workers on, 1 without — before building a controller. It recreates a too-small pool only while nothing is running on it, never shrinks one, and falls back to a single-worker pool (with `ok = false`) when the cluster profile cannot supply more: acquisition must not depend on the optional workers.
- **`mabr.shutdownPool()`** — its counterpart, called last in `App.delete` when **Settings ▸ Shut down parallel pool on exit** is on (the default). It declines to delete a *busy* pool by the same test `mabr.pool` uses, since by then MABR's own workers have been killed and waited for and anything still running belongs to somebody else.

## Design principles 📐

Worth preserving in any change:

1. **No busy-waits.** Anything waiting on a worker listens to an event. The only bounded waits are the startup handshakes.
2. **Messages for control, shared memory for bulk data.** Commands and state travel as queue messages; samples go through the ring buffer, and the compute workers' results through double-buffered memory maps. Never smuggle one through the other.
3. **No reference cycles in the data model.** `Recording` doesn't know who owns it; decimation is passed in explicitly.
4. **The GUI process draws and decides; it does not compute.** Signal processing lives in `mabr.compute.Pipeline`, in one place, and runs in whichever process is available — never in two implementations that could drift.
5. **Metrics are pure functions** in `+metrics`, shared by the live and offline paths — so a number shown during acquisition and the same number computed afterwards *cannot* disagree.
6. **The stimulus boundary stays closed.** No signal generation or calibration inside MABR.
7. **The `.abr` contract is tested, not assumed.** If you touch `mabr.data.io`, run `verify_data_roundtrip` — a failure there is a breaking change for the offline pipeline, not a test to update.
8. **Filters and artifact flags never destroy data.** Files hold the raw trace; rejection marks, never deletes.
9. **Optional means optional.** Neither stimgen nor the compute workers may be a precondition for acquiring; each degrades on its own and says so.

## Conventions

- **Logging:** `mabr.log.vprintf(level,[red],msg,...)` — a facade over `granary.printf` with the same calling convention; level 0 + red for critical, and an `MException` in place of the message logs identifier, message, stack and causes as **one** record attributed to the catch site. Three things about it are granary's: **two gates** (`GVerbosity`, default 1, for the command window; `GLogVerbosity`, default `Inf`, for the file — a quiet console no longer throws away the record); **a message given no values is literal text** (so `me.message` or a Windows path is never mangled by its own `\` and `%`); and caller attribution, which skips the front doors named in `FacadeFiles`. `mabr.log.configure` wires granary to this installation (`LogRoot` = the repo, `LogDirName` = `.error_logs`, `PrefGroup` = `MABR`, `FacadeFiles` = `{'vprintf.m','StimgenLogSink.m'}`) and is called lazily from `vprintf` in every process, since granary's settings are per MATLAB session and the workers are separate processes. `mabr.log.logFile` names the current file — what a bug report attaches. stimgen's messages land in the same file through `mabr.log.StimgenLogSink`.
- **Error identifiers:** `mabr:<pkg>:<Class>:<what>` — e.g. `mabr:stim:Schedule:tooLong`. Grep-able and asserted on in tests.
- **File formats:** every structured on-disk artifact is a MAT-file with a distinctive extension holding a single named variable — `.abr` (`ABR_Data`), `.stimlog` (`MABR_StimLog`), `.torg` (`View`), `.mabrcfg` (`MABRConfig`). The one deliberate exception is the `.notes` crash journal, which is plain UTF-8 text. See [[Data Model and File Formats]].
- **Settings persist twice:** a new setting goes into MABR prefs (group `MABR`) *and* into `App.captureConfiguration`, so it reaches both the "last used" memory and a saved configuration (and with it the `LastSession` recall).
- **Window positions:** every window persists its position via `mabr.ui.WindowPos` (prefs group `MABR`), clamped back onto the current display on restore. New dialogs must do the same.
- **Axes:** every axes MABR creates goes through `mabr.ui.hideAxesToolbar` — the plots are timer-driven views whose autoscaling fights the toolbar's zoom state.
- **Naming in `+metrics`:** `rms_metric`, `find_peaks` — suffixed/renamed to avoid shadowing the toolbox functions they call.
- **Tests:** a `verify_*.m` script passes by returning without throwing, needs no hardware, and is auto-discovered by the TestRunner window. See [[Verification Suite]].

## Known landmines 💣

- `batchABRAnalysis` (offline pipeline) has a **stale-signature bug — do not fix it**; call `parseABRFiles`/`extractABRResponses` with name-value syntax instead, or use the [[Offline Analysis Classes]].
- stimgen's `VariantReselectOnUpdate`, `StimCalibration.loadobj` and `StimType.fromStruct` quirks are worked around in `fromStimgen` — see [[Stimulus Pipeline]] before touching the importer.
- `extract_sweeps`' slice boundary is load-bearing — see [[Acquisition Engine]] § Sweep extraction before changing how it reads the ring.
- `uipanel` has no usable `Enable` in R2021b; the stimulation-only greying of the Acquisition panel is done per-control plus foreground colours, ordered so `syncAcquisitionEnables` runs **last**. Read its comments before rearranging the `sync*` calls.
- The legacy `+abr` package was retired at cutover and is recoverable from git history. Don't reintroduce it.

## Where history lives

The rewrite's rationale is recorded in `MABR Complete Refactor — Ground-Up Rewrite.md` at the repository root; `CLAUDE.md` carries the same map in condensed form for AI-assisted work, and `docs/` holds the repo-side prose. This wiki is the only published copy of the user and developer guide — there is no `wiki/` folder in the repository.

---

➡️ Start with [[Architecture]].
