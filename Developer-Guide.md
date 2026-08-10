# 🛠️ Developer Guide

> **Track:** 🛠️ Developer · The map of the developer pages, the layout of the code, and the rules the design is built on.

## The developer track

| Page | Covers |
| --- | --- |
| [[Architecture]] | The shape of the system: two processes, the boundaries, program flow |
| [[Acquisition Engine]] | The parpool worker, ring buffer, command/state protocol, lifecycle |
| [[Stimulus Pipeline]] | The `StimulusSet` contract, the stimgen bridge, `Schedule` internals |
| [[Data Model and File Formats]] | `Recording`/`Block`/`Session`, and the `.abr`/`.stimlog`/`.torg`/`.mabrcfg` formats |
| [[Extending MABR]] | Supplying stimuli, custom advance criteria, alternative front ends, new metrics |
| [[Verification Suite]] | The hardware-free tests, the TestRunner window, and the rig diagnostic |

## Lay of the land 🗺️

Everything lives in the **`+mabr`** package namespace. There is no build system; `MABR.m` genpath-adds the tree and opens the app.

| Where | What |
| --- | --- |
| `+mabr/+acq/` | Acquisition engine: `Engine`, `worker_loop`, `RingBuffer`, `Cmd`/`State` enums |
| `+mabr/+data/` | Data model + IO: `Recording`, `Block`, `Session`, `io` |
| `+mabr/+stim/` | Stimulus boundary: `StimulusSet`, `fromStimgen`, `Schedule`, `CalibrationAdapter`, `+advance/` criteria |
| `+mabr/+metrics/` | Small pure tested functions: onsets, sweep extraction, correlations, SNR, peaks |
| `+mabr/+ui/` | GUI: `App`, `AcqController`, `LivePlot`, `TraceOrganizer`, `TraceInspector`, dialogs |
| `+mabr/+log/` | `vprintf`, gated on global `GVerbosity` (−1…3); also writes `.error_logs/` |
| `+mabr/` (root) | The four top-level **value objects** (below) |
| `tests/` | The verification scripts — see [[Verification Suite]] |
| `abr_analysis/` | The separate offline pipeline — **unchanged by the rewrite, leave it alone** |
| `external/stimgen` | Optional GPL-3.0 submodule (MABR itself is proprietary — the submodule stores only a commit pointer) |

### The four top-level value objects

Plain value classes at the package root; nothing inherits from any of them:

- **`mabr.Config`** — compiled-in constants (`DACSampleRate` 192 kHz, `ADCSampleRate` 12 kHz, `frameLength` 1024, `maxInputBufferLength` 2²⁶) and runtime paths. Deliberately **not a superclass** — the app and engine each hold a copy.
- **`mabr.ArtifactPolicy`** — the rejection criterion (`none`/`voltage`/`rms`), thresholds in volts, and `Repeat`.
- **`mabr.FilterPolicy`** — the display chain: high pass / low pass / notch switches plus a shared Butterworth order. `design(Fs)` caches the chain; `apply` is zero-phase (`filtfilt` ⇒ realized response is |H|², corners at −6 dB, which is what `response()` reports). An undesigned policy passes input through — the same opt-in rule `Recording` follows.
- **`mabr.AudioSettings`** — device, `[signal timing]` channel maps, calibration `MicChannel`, `Testing`, `StimulationOnly`.

All four share the same persistence pattern: `loadPrefs`/`savePrefs` (MATLAB prefs group `MABR`, the "last used" memory) and `toStruct`/`fromStruct` (**plain structs** for the `.mabrcfg` configuration file — never classdef objects, so a file saved by one version keeps loading after a class gains or loses a property; restoration is defensive, field by field).

## Design principles 📐

Worth preserving in any change:

1. **No busy-waits.** Anything waiting on the worker listens to an event. The one bounded wait in the program is the startup handshake.
2. **Messages for control, shared memory for bulk data.** Commands and state travel as queue messages; only samples go through the ring buffer. Never smuggle one through the other.
3. **No reference cycles in the data model.** `Recording` doesn't know who owns it; decimation is passed in explicitly.
4. **Metrics are pure functions** in `+metrics`, shared by the live and offline paths — so a number shown during acquisition and the same number computed afterwards *cannot* disagree.
5. **The stimulus boundary stays closed.** No signal generation or calibration inside MABR.
6. **The `.abr` contract is tested, not assumed.** If you touch `mabr.data.io`, run `verify_data_roundtrip` — a failure there is a breaking change for the offline pipeline, not a test to update.
7. **Filters and artifact flags never destroy data.** Files hold the raw trace; rejection marks, never deletes.

## Conventions

- **Logging:** `mabr.log.vprintf(level,[red],fmt,...)`; level 0 + red for critical.
- **Error identifiers:** `mabr:<pkg>:<Class>:<what>` — e.g. `mabr:stim:Schedule:tooLong`. Grep-able and asserted on in tests.
- **File formats:** every on-disk artifact is a MAT-file with a distinctive extension holding a single named struct/variable — `.abr` (`ABR_Data`), `.stimlog` (`MABR_StimLog`), `.torg` (`View`), `.mabrcfg` (`MABRConfig`).
- **Window positions:** every window persists its position via `mabr.ui.WindowPos` (prefs group `MABR`), clamped back onto the current display on restore. New dialogs must do the same.
- **Naming in `+metrics`:** `rms_metric`, `find_peaks` — suffixed/renamed to avoid shadowing the toolbox functions they call.
- **Tests:** a `verify_*.m` script passes by returning without throwing, needs no hardware, and is auto-discovered by the TestRunner window. See [[Verification Suite]].

## Known landmines 💣

- `batchABRAnalysis` (offline pipeline) has a **stale-signature bug — do not fix it**; call `parseABRFiles`/`extractABRResponses` with name-value syntax instead.
- stimgen's `VariantReselectOnUpdate` and `StimCalibration.loadobj` quirks are worked around in `fromStimgen` — see [[Stimulus Pipeline]] before touching the importer.
- `uipanel` has no usable `Enable` before R2021b's successors; the stimulation-only greying of the Acquisition panel is done per-control plus foreground colors, ordered so `syncAcquisitionEnables` runs **last**. Read its comments before rearranging the `sync*` calls.
- The legacy `+abr` package was retired at cutover; it is recoverable from git history / the `master` branch. Don't reintroduce it.

## Where history lives

The rewrite's rationale is recorded in `MABR Complete Refactor — Ground-Up Rewrite.md` at the repository root; `CLAUDE.md` carries the same map in condensed form for AI-assisted work.

---

➡️ Start with [[Architecture]].
