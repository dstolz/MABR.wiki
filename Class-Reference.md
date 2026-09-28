# 📘 Class Reference

Every class in MABR, and every package function worth knowing by name, grouped by
package and alphabetical within a group. Each linked name has its own **reference page**:
a class diagram, its members, its contract, and the defaults that are decisions rather
than accidents. Packages made of small functions (`mabr.metrics`, `mabr.log`,
`mabr.stim.strategy`, …) get one page for the package.

> 🧭 **Where to start instead.** This is a *directory*: use it when you know
> which class you need and want its members. If you do not yet know where a class
> sits, read [[Architecture]] for the whole picture, [[Acquisition Engine]] for the
> recording path, [[Compute Workers]] for the signal processing beside it,
> [[Stimulus Pipeline]] for the plan, and [[Data Model and File Formats]] for what lands
> on disk. Each of those names the classes that do the work.

Three layers, in order of authority. Read down when you need more, not up:

| Layer | Answers |
|---|---|
| The class's own header comment in the source | Why it works this way, at length. **Authoritative** |
| This index and the reference pages under it | What the members are, how they relate, what the defaults mean |
| The guide pages ([[Running an Experiment]], [[Acquisition Engine]], …) | How to get a job done |

> 🔀 **Source links point at `master`.** The `+mabr` rewrite is the code on `master`.
> The legacy `+abr` package it replaced was retired at cutover and survives only in git
> history. See [[Developer Guide]] § Where history lives.

> 📦 **stimgen and granary classes are not listed here.** Both are
> separately released submodules pinned to an exact commit:
> [stimgen](https://github.com/dstolz/stimgen) (stimuli and calibration, optional) and
> [granary](https://github.com/dstolz/granary) (the logger, required). Their class
> inventories belong to their own repositories. Start at [[Designing Stimuli]] for the
> stimgen seam and [[mabr.log|mabr.log-Class-Reference]] for the granary one.

## Everything at a glance

```mermaid
graph TB
    subgraph UI["mabr.ui: view and control"]
        App[App]
        AcqController[AcqController]
        LivePlot[LivePlot]
        MetricPlot[MetricPlot]
        ProgressMonitor[ProgressMonitor]
        TraceOrganizer[TraceOrganizer]
        TraceInspector[TraceInspector]
        StimulusViewer[StimulusViewer]
        TestRunner[TestRunner]
        UINotes[Notes]
    end
    subgraph STIM["mabr.stim: what to play, and when"]
        StimulusSet[StimulusSet]
        Schedule[Schedule]
        PlayPlan[PlayPlan]
        CalibrationAdapter[CalibrationAdapter]
    end
    subgraph ACQ["mabr.acq: the recording path"]
        Engine[Engine]
        RingBuffer[(RingBuffer)]
        worker[worker_loop]
    end
    subgraph COMPUTE["mabr.compute: the signal processing"]
        Pipeline[Pipeline]
        ComputeEngine[ComputeEngine]
        computeLoop[compute_loop]
        Buffers[(LiveBuffer / MetricBuffer / RequestBuffer)]
        ConditionStore[ConditionStore]
    end
    subgraph DATA["mabr.data: what is kept"]
        Session[Session]
        Block[Block]
        Recording[Recording]
        io[io]
        SessionNotes[SessionNotes]
    end
    subgraph POLICY["mabr: value objects and the pool"]
        Config[Config]
        ArtifactPolicy[ArtifactPolicy]
        FilterPolicy[FilterPolicy]
        AudioSettings[AudioSettings]
        ViewPolicy[ViewPolicy]
        pool[pool / shutdownPool]
    end
    subgraph ANALYSIS["mabr.analysis: offline, after the fact"]
        ASession[analysis.Session]
        AHelpers[Filter / Artifacts / PermTest / Threshold / Plot]
    end

    App --> AcqController
    App --> StimulusSet
    App --> AudioSettings
    App --> ArtifactPolicy
    App --> FilterPolicy
    App --> ViewPolicy
    App --> MetricPlot
    App --> ProgressMonitor
    App --> StimulusViewer
    App --> TestRunner
    App --> UINotes
    App -. sizes .-> pool
    AcqController --> Engine
    AcqController --> Schedule
    AcqController --> Session
    AcqController --> Pipeline
    AcqController --> ComputeEngine
    AcqController --> LivePlot
    AcqController --> TraceOrganizer
    MetricPlot --> AcqController
    MetricPlot --> ConditionStore
    ProgressMonitor --> Schedule
    Schedule --> StimulusSet
    Schedule --> PlayPlan
    Engine --> RingBuffer
    Engine -. parfeval .-> worker
    worker --> PlayPlan
    worker --> RingBuffer
    ComputeEngine -. parfeval .-> computeLoop
    computeLoop --> Pipeline
    computeLoop --> RingBuffer
    computeLoop --> Buffers
    ComputeEngine --> Buffers
    Pipeline --> FilterPolicy
    Pipeline --> ArtifactPolicy
    Session --> Block
    Block --> Recording
    Recording --> FilterPolicy
    Session --> io
    Session --> SessionNotes
    Block --> SessionNotes
    TraceOrganizer --> UINotes
    UINotes --> SessionNotes
    TraceOrganizer --> TraceInspector
    CalibrationAdapter --> AudioSettings
    io -. ".abr files" .-> ASession
    ASession --> AHelpers
```

<!-- BEGIN CLASS INDEX -->
## Policy, constants and the pool: `mabr`

Five plain **value** objects and two package functions. None of the value objects is a
superclass of anything; the app and the engine hold copies. Four of the five persist
themselves in MATLAB prefs (group `MABR`) and round-trip through `toStruct`/`fromStruct`
into a `.mabrcfg` configuration file. `Config` is the exception: it is built, not saved.

| Class | What it is |
|---|---|
| [[mabr.ArtifactPolicy\|mabr.ArtifactPolicy-Class-Reference]] | What counts as an artifact (none / voltage / rms, thresholds in volts), and whether to re-present what was lost. |
| [[mabr.AudioSettings\|mabr.AudioSettings-Class-Reference]] | ASIO device, sample rate, channel mapping, microphone input, amplifier gain, and the Test Mode / Stimulation-only switches. |
| [[mabr.Config\|mabr.Config-Class-Reference]] | Streaming constants, the DAC rate (immutable per object) and the analysis rate derived from it, required toolboxes, runtime paths. |
| [[mabr.FilterPolicy\|mabr.FilterPolicy-Class-Reference]] | The digital filter chain applied to *viewed* data, never to what is saved. |
| [[mabr.ViewPolicy\|mabr.ViewPolicy-Class-Reference]] | Which viewer windows open by themselves at Start. |

| Function | What it is |
|---|---|
| [[mabr.pool\|mabr.pool-Class-Reference]] | The parallel pool MABR's workers run on, made the right size before the first worker launches. |
| [[mabr.shutdownPool\|mabr.shutdownPool-Class-Reference]] | Take that pool away again when the GUI closes, unless something else is still using it. |

## Acquisition engine: `mabr.acq`

The load-bearing subsystem: a warm parallel-pool worker, one memory-mapped ring buffer,
and commands/state as messages rather than shared memory. Guide: [[Acquisition Engine]].

| Class | What it is |
|---|---|
| [[mabr.acq.Cmd\|mabr.acq.Cmd-Class-Reference]] | Commands sent client → worker. |
| [[mabr.acq.Engine\|mabr.acq.Engine-Class-Reference]] | Client-side controller for the acquisition worker. |
| [[mabr.acq.RingBuffer\|mabr.acq.RingBuffer-Class-Reference]] | The memory-mapped circular sample buffer shared by worker and client. |
| [[mabr.acq.State\|mabr.acq.State-Class-Reference]] | Acquisition state reported worker → client. |
| [[mabr.acq.StateEventData\|mabr.acq.StateEventData-Class-Reference]] | Payload for the Engine's `StateChanged` / `WorkerError` events. |

| Function | What it is |
|---|---|
| [[mabr.acq.worker_loop\|mabr.acq.worker_loop-Class-Reference]] | The loop that runs **on** the worker: owns the audio device, synthesizes each frame from the run's `PlayPlan`, writes the ring buffer. |

## Compute workers: `mabr.compute`

Every computation made from recorded samples while a schedule runs, in one object
(`Pipeline`) that either the controller or one of two optional worker processes steps.
Bulk traffic between them is memory-mapped and double-buffered. Guide: [[Compute Workers]].

| Class | What it is |
|---|---|
| [[mabr.compute.Cmd\|mabr.compute.Cmd-Class-Reference]] | Commands sent client → compute worker. |
| [[mabr.compute.ComputeEngine\|mabr.compute.ComputeEngine-Class-Reference]] | Client-side facade for the DSP and metrics workers: launch, watchdog, relaunch, slots. |
| [[mabr.compute.ConditionStore\|mabr.compute.ConditionStore-Class-Reference]] | The per-condition sweep table the online analysis evaluates over. |
| [[mabr.compute.LiveBuffer\|mabr.compute.LiveBuffer-Class-Reference]] | What the DSP worker publishes for the live view: sufficient statistics, never sweeps. |
| [[mabr.compute.MessageEventData\|mabr.compute.MessageEventData-Class-Reference]] | Payload for `ComputeEngine` events. |
| [[mabr.compute.MetricBuffer\|mabr.compute.MetricBuffer-Class-Reference]] | What the metrics worker publishes: one value per condition per analysis slot. |
| [[mabr.compute.Pipeline\|mabr.compute.Pipeline-Class-Reference]] | Sweep extraction, filtering, artifact preview, correlation, per-condition statistics, and finalization DSP. |
| [[mabr.compute.PublishBuffer\|mabr.compute.PublishBuffer-Class-Reference]] | Base class: a double-buffered memory-mapped table with a sequence word. |
| [[mabr.compute.RequestBuffer\|mabr.compute.RequestBuffer-Class-Reference]] | What the client asks of the workers: cadences and the per-slot job table. |
| [[mabr.compute.State\|mabr.compute.State-Class-Reference]] | What a compute worker reports it is doing. |

| Function | What it is |
|---|---|
| [[mabr.compute.compute_loop\|mabr.compute.compute_loop-Class-Reference]] | The loop that runs **on** a compute worker, in either the `dsp` or the `metrics` role. |
| [[mabr.compute.evaluateJobs\|mabr.compute.compute_loop-Class-Reference]] | Evaluate the requested online metrics over a condition table, time-boxed. Documented on the `compute_loop` page. |

## Data model and I/O: `mabr.data`

Guide: [[Data Model and File Formats]].

| Class | What it is |
|---|---|
| [[mabr.data.Block\|mabr.data.Block-Class-Reference]] | One stimulus condition's acquired result. |
| [[mabr.data.io\|mabr.data.io-Class-Reference]] | Save/load: the `.abr` writer, the `.stimlog` writer, file naming, and the legacy importer. |
| [[mabr.data.Recording\|mabr.data.Recording-Class-Reference]] | One acquired channel plus segmentation and metric helpers, with a cached filtered trace. |
| [[mabr.data.Session\|mabr.data.Session-Class-Reference]] | Top-level session: subject, rates, schedule, and the completed blocks. |
| [[mabr.data.SessionNotes\|mabr.data.SessionNotes-Class-Reference]] | The rig notebook: timestamped free-text notes, saved into every file the session writes. |

## Stimulus adapter: `mabr.stim`

MABR does not generate or calibrate signals; it adapts what an external package supplies
and then owns presentation entirely. Guides: [[Stimulus Pipeline]], [[Designing Stimuli]].

| Class | What it is |
|---|---|
| [[mabr.stim.CalibrationAdapter\|mabr.stim.CalibrationAdapter-Class-Reference]] | Calibrate *this* rig through stimgen, over MABR's own audio path. |
| [[mabr.stim.PlayPlan\|mabr.stim.PlayPlan-Class-Reference]] | A run's play matrix, described rather than materialized, and rendered a frame at a time. |
| [[mabr.stim.Schedule\|mabr.stim.Schedule-Class-Reference]] | Turns a `StimulusSet` into an ordered presentation plan and renders each run. |
| [[mabr.stim.StimulusSet\|mabr.stim.StimulusSet-Class-Reference]] | A validated bank of single, pre-computed stimuli. |

| Function or package | What it is |
|---|---|
| [[mabr.stim.demoStimuli\|mabr.stim.demoStimuli-Class-Reference]] | Built-in tone-pip bank, for testing and demos only. |
| [[mabr.stim.fromStimgen\|mabr.stim.fromStimgen-Class-Reference]] | Convert a `.spl` bank, a live `StimPlayer`, a `StimPlay`, or a `StimType` into a `StimulusSet`. |
| `mabr.stim.stimgenAvailable` ([source](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/stimgenAvailable.m)) | Is the optional submodule on the path? Everything stimgen-dependent is gated on it. Covered on the `fromStimgen` page. |
| [[mabr.stim.advance\|mabr.stim.advance-Class-Reference]] | Advance criteria: `num_sweeps`, `corr_threshold`, and the contract (`context`, `validate`, `custom_template`) for writing your own. |
| [[mabr.stim.strategy\|mabr.stim.strategy-Class-Reference]] | Custom presentation strategies: `context`, `validate`, `normalize`, `sampleContext`, `custom_template`. |

## Metrics: `mabr.metrics`

Small, separately tested pure functions. No classes: each is one job, callable on its own
arguments, which is what makes them testable without a rig.

| Package | What it is |
|---|---|
| [[mabr.metrics\|mabr.metrics-Class-Reference]] | Sweep extraction, onset recovery, artifact detection, correlation, RMS, SNR, error bands, the t quantile, and the alignment report. |
| [[mabr.metrics.online\|mabr.metrics.online-Class-Reference]] | The per-condition metrics the online analysis window plots: the built-in `catalog`, the `context` they are called with, and the contract for your own. |

## Logging: `mabr.log`

MABR's seam onto the [granary](https://github.com/dstolz/granary) logger.

| Class or package | What it is |
|---|---|
| [[mabr.log\|mabr.log-Class-Reference]] | `vprintf` (the facade every message goes through), `configure`, `logFile`, `granaryAvailable`. |
| [[mabr.log.StimgenLogSink\|mabr.log.StimgenLogSink-Class-Reference]] | Routes stimgen's log messages through MABR's logger, so a session writes one log. |

## GUI: `mabr.ui`

Guides: [[The Main Window]], [[Viewing Your Data]], [[Online Analysis]].

| Class | What it is |
|---|---|
| [[mabr.ui.AcqController\|mabr.ui.AcqController-Class-Reference]] | Wires the UI to the engine; owns the Engine, compute workers, Session, Schedule, and program state. |
| [[mabr.ui.App\|mabr.ui.App-Class-Reference]] | The main acquisition window: panels, menus, toolbar, configuration files, session recall. |
| [[mabr.ui.Icon\|mabr.ui.Icon-Class-Reference]] | Renders a 16×16 toolbar `CData` from ASCII art. |
| [[mabr.ui.LivePlot\|mabr.ui.LivePlot-Class-Reference]] | The live view: latest sweep, and one running mean per stimulus laid out by parameter. |
| [[mabr.ui.Marker\|mabr.ui.Marker-Class-Reference]] | A peak marker (point + label) on a trace axes. |
| [[mabr.ui.MetricPlot\|mabr.ui.MetricPlot-Class-Reference]] | The online analysis window: one metric across conditions, refreshed while the schedule runs. |
| [[mabr.ui.Notes\|mabr.ui.Notes-Class-Reference]] | The rig notebook as a reusable GUI component: window, panel, button, or toolbar entry. |
| [[mabr.ui.ProgState\|mabr.ui.ProgState-Class-Reference]] | Foreground program-flow state for the controller. |
| [[mabr.ui.ProgStateEventData\|mabr.ui.ProgStateEventData-Class-Reference]] | Payload for every `AcqController` event. |
| [[mabr.ui.ProgressMonitor\|mabr.ui.ProgressMonitor-Class-Reference]] | How far the schedule has got: a lamp and a header, or bars, or a heat map. |
| [[mabr.ui.StimulusViewer\|mabr.ui.StimulusViewer-Class-Reference]] | Read-only inspector for the loaded bank: waveform, spectrum, parameters. |
| [[mabr.ui.TestRunner\|mabr.ui.TestRunner-Class-Reference]] | The verification suite as a window; the list is discovered, not declared. |
| [[mabr.ui.Trace\|mabr.ui.Trace-Class-Reference]] | One waveform in the stacked view, with its display state and markers. |
| [[mabr.ui.TraceInspector\|mabr.ui.TraceInspector-Class-Reference]] | The measurement window: one trace, full size, with search windows and draggable picks. |
| [[mabr.ui.TraceOrganizer\|mabr.ui.TraceOrganizer-Class-Reference]] | Interactive stacked-waveform viewer, with `.torg` save/load. |
| [[mabr.ui.WindowPos\|mabr.ui.WindowPos-Class-Reference]] | Remember where a window was left, clamped back onto a display that still exists. |

| Function | What it is |
|---|---|
| [[mabr.ui.AudioSettingsDialog\|mabr.ui.AudioSettingsDialog-Class-Reference]] | Modal editor over an `AudioSettings`; Commit applies without closing. |
| [[mabr.ui.FilterDialog\|mabr.ui.FilterDialog-Class-Reference]] | Modal editor over a `FilterPolicy`, with a log-frequency response plot. |
| [[mabr.ui.RepetitionsDialog\|mabr.ui.RepetitionsDialog-Class-Reference]] | Modal editor returning a repetition vector, with a live total and duration. |
| [[mabr.ui.hideAxesToolbar\|mabr.ui-Functions-Class-Reference]] | Switch off the interactive axes toolbar; every axes MABR creates goes through it. |
| [[mabr.ui.wikiURL\|mabr.ui-Functions-Class-Reference]] | The address of a wiki page. The one place the wiki's URL lives. |
| [[mabr.ui.wikiLink\|mabr.ui-Functions-Class-Reference]] | A hyperlink to a wiki page, for any uifigure layout. |

## Offline analysis: `mabr.analysis`

The object-oriented counterpart of `abr_analysis/`, reading the same `.abr` files. Every
static method does one thing to one unit; batching is the caller's loop. Guide:
[[Offline Analysis Classes]].

| Class | What it is |
|---|---|
| [[mabr.analysis.Artifacts\|mabr.analysis.Artifacts-Class-Reference]] | Per-sweep artifact detection for one condition. Flags, never deletes. |
| [[mabr.analysis.Filter\|mabr.analysis.Filter-Class-Reference]] | Zero-phase FIR band applied to the whole continuous trace before segmentation. |
| [[mabr.analysis.PermTest\|mabr.analysis.PermTest-Class-Reference]] | Vectorized sign-flip permutation test for one condition. |
| [[mabr.analysis.Plot\|mabr.analysis.Plot-Class-Reference]] | Figures for offline analysis, from plain data, with its own perceptually uniform palettes. |
| [[mabr.analysis.Progress\|mabr.analysis.Progress-Class-Reference]] | Minimal console progress counter. |
| [[mabr.analysis.Session\|mabr.analysis.Session-Class-Reference]] | One session (one folder of `.abr` files), loaded and reprocessed: parse, segment, reject, detect, estimate thresholds. |
| [[mabr.analysis.Threshold\|mabr.analysis.Threshold-Class-Reference]] | Response detection on one condition, threshold estimation on one series. |
<!-- END CLASS INDEX -->

## Not in the `+mabr` namespace

| Where | What |
|---|---|
| [`abr_analysis/`](https://github.com/dstolz/MABR/tree/master/abr_analysis) | The **offline** batch pipeline: function-based, separate, and untouched by the rewrite. See [[Analyzing Your Data]]. |
| [`tests/`](https://github.com/dstolz/MABR/tree/master/tests) | The hardware-free verification suite. See [[Verification Suite]]. |
| [`external/`](https://github.com/dstolz/MABR/tree/master/external) | The two submodules: `granary` (the logger, required) and `stimgen` (stimuli and calibration, optional). |
| [`MABR.m`](https://github.com/dstolz/MABR/blob/master/MABR.m) | The launcher: `genpath`-adds every subfolder, wires the logger, and opens `mabr.ui.App`. |

## See also

- [[Home]]: start here
- [[Architecture]]: how the packages fit together
- [[Acquisition Engine]]: the worker, the ring buffer, and the command/state protocol
- [[Compute Workers]]: the DSP and metrics workers, and how they degrade
- [[Stimulus Pipeline]]: what a `StimulusSet` requires of its source, and what `Schedule` decides and why
- [[Data Model and File Formats]]: the `.abr`, `.stimlog`, `.notes`, `.torg` and `.mabrcfg` files
- [[Extending MABR]]: writing your own advance criterion, presentation strategy, or online metric
- [[Verification Suite]]: the tests that hold all of this to its contract
