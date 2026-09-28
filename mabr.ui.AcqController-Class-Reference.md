# `mabr.ui.AcqController` Class Reference

Member-by-member reference for the object that turns user actions into engine commands and
engine events into program flow:
[+mabr/+ui/AcqController.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/AcqController.m).

For the run in prose, read [[Running an Experiment]]; for the engine below it,
[[Acquisition Engine]]; for the signal processing it delegates, [[Compute Workers]].

## Table of contents

- [Class diagram](#class-diagram)
- [No global state, no busy-wait, no signal processing](#no-global-state-no-busy-wait-no-signal-processing)
- [Properties](#properties)
- [Events](#events)
- [Public methods](#public-methods)
- [Static methods](#static-methods)
- [The run cycle](#the-run-cycle)
- [Two timers, split by priority](#two-timers-split-by-priority)
- [`verifyTimingLoop` — the pre-flight check](#verifytimingloop--the-pre-flight-check)
- [Finalization: `Pipeline.finalize` + `assemble_blocks`](#finalization-pipelinefinalize--assemble_blocks)
- [`alignmentCheck` — is each sweep the presentation it claims to be?](#alignmentcheck--is-each-sweep-the-presentation-it-claims-to-be)
- [Stimulation-only](#stimulation-only)
- [Notes and the acquisition context](#notes-and-the-acquisition-context)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one. Defaults shown are decisions.

```mermaid
classDiagram
    class AcqController {
        <<handle>>
        +Config
        +Engine
        +Session
        +Stimuli
        +Schedule
        +LivePlot
        +Pipeline
        +State
        +Testing
        +UsingCompute
        +Compute
        +TimingVerified
        +LastAlignment
        +Window = [0 0.01]
        +AdvanceFcn = @num_sweeps
        +AdvanceParams
        +Filters
        +Artifacts
        +AmplifierGain = 1
        +AuxPeriod = 0.5
        +FinalizeTimeout = 30
        #LiveTimer
        #AuxTimer
        #PendingLive
        #LiveSnap
        #CurMetrics
        #CurRun
        #CurSeq
        #CurPol
        #CurOnsets
        #CurStim
        #CurLabels
        #CurParams
        #LastRunStimulus
        #SelfTestActive
        #VerifiedAudioConfig
        #FinalizeTimer
        #FinalizePending
        +AcqController(cfg, testing, progressFcn, stimOnly, useCompute)
        +delete()
        +waitUntilReady(timeout)
        +usingWorkerDSP()
        +setStimuli(stimuli)
        +setLivePlot(lp)
        +start()
        +pauseAcq()
        +resumeAcq()
        +stopBlock()
        +abort()
        +noteContext()
        +liveSnapshot()
        +alignmentCheck(F)
        +canRepeat()
        +repeatLastBlock()
        +workerRole(stimOnly)$
        #verifyTimingLoop()
        #live_tick_body()
        #aux_tick_body()
        #finalize_run()
        #assemble_blocks(F)
        #on_finalized(e)
        #on_finalize_timeout()
        #log_stim_run()
        #stimParams(idx)
        #advance_met()
    }

    AcqController --> Engine : prep / run / stop
    AcqController --> Pipeline : step, finalize (in-process path)
    AcqController --> ComputeEngine : Compute — live(), finalize(), configure()
    AcqController --> Session
    AcqController --> Schedule
    AcqController --> StimulusSet
    AcqController --> LivePlot : updateStats
    AcqController --> FilterPolicy : Filters
    AcqController --> ArtifactPolicy : Artifacts
    App --> AcqController : owns, reuses across Start clicks
    TraceOrganizer ..> AcqController : listenTo(BlockReady)
    MetricPlot ..> AcqController : liveSnapshot()
    SessionNotes ..> AcqController : ContextFcn = noteContext
```

## No global state, no busy-wait, no signal processing

Engine `State` transitions arrive as **events**, and a single explicit
[[mabr.ui.ProgState|mabr.ui.ProgState-Class-Reference]] drives program flow, replacing the
legacy `abr.stateProgram` global-driven state machine.

The controller **does no signal processing of its own.** Every computation made from
recorded samples — sweep extraction, the display filter chain, the artifact preview, the
onset-contrast correlation, the per-condition statistics, and the finalization DSP — is
[[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]]. The controller owns one
(`Pipeline`) and, when the compute workers were asked for and the pool could hold them, a
[[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] (`Compute`) that
runs the same pipeline on a DSP worker. Every path checks `Compute.hasDSP()` first and does
the work in-process otherwise — so a controller built without workers, which is what every
verification script builds, is the in-process path by construction.

Because the worker polls commands every frame, an online advance criterion can stop a run
the moment a response is detected — **for blocked strategies only**. An intermixed run
always plays to completion: stopping it early would truncate whichever stimuli fell last,
unbalancing the design.

## Properties

### `SetAccess = private`

| Property | Type | Role |
|---|---|---|
| `Config` | `mabr.Config` | Captured at construction — every rate the controller reasons with comes off this copy, which is why a sample-rate change rebuilds the controller |
| `Engine` | `mabr.acq.Engine` | The acquisition worker |
| `Session` | `mabr.data.Session` | Blocks, output path, notes |
| `Stimuli` | `mabr.stim.StimulusSet` | The bank |
| `Schedule` | `mabr.stim.Schedule` | The plan |
| `LivePlot` | `mabr.ui.LivePlot` | Empty when no live view is wanted (stimulation-only, or switched off in `ViewPolicy`) |
| `Pipeline` | `mabr.compute.Pipeline` | The in-process pipeline; follows every run, so it can cover a worker that dies mid-run |
| `State` | `mabr.ui.ProgState` | Program flow; default `Idle` |
| `Testing` | `logical` | Test Mode (loopback) |
| `UsingCompute` | `logical` | Were the compute workers asked for at construction? |
| `Compute` | `mabr.compute.ComputeEngine` or `[]` | `[]` when not asked for, or the workers failed to start |
| `TimingVerified` | `logical` | Has the loop-back been confirmed for the **current** audio config? |
| `LastAlignment` | struct or `[]` | The last finished run's alignment report (see [`alignmentCheck`](#alignmentcheck--is-each-sweep-the-presentation-it-claims-to-be)) |

### Public, and **settable while acquiring**

| Property | Default | Role |
|---|---|---|
| `Window` | `[0 0.01]` s | ADC window relative to onset. Re-configures the pipeline, which re-extracts from the ring |
| `AdvanceFcn` | `@mabr.stim.advance.num_sweeps` | The criterion |
| `AdvanceParams` | `targetSweeps 512`, `corrThreshold 0.5`, `minSweeps 32`, `maxSweeps Inf` | `targetSweeps` is overwritten per run with the run's presentation count |
| `Filters` | `mabr.FilterPolicy` | Display filtering of everything **viewed** |
| `Artifacts` | `mabr.ArtifactPolicy` | How sweeps are judged, and whether losses are made up |
| `AmplifierGain` | `1` | Linear V/V gain ahead of the recorder; the pipeline divides the signal by it, so everything computed and every `.abr`'s `Data` is volts at the electrodes. Must be positive and finite. `App` sets it from `AudioSettings.recordingGain()` |
| `AuxPeriod` | `0.5` s | Period of the low-priority timer; applied on assignment, mid-run included (the timer is stopped and restarted) |
| `FinalizeTimeout` | `30` s | How long the DSP worker is given to finalize a run (plus a per-sample allowance) before the controller does it itself |

> 🔑 **`Filters`, `Artifacts`, `Window` and `AmplifierGain` may be reassigned
> mid-acquisition.** Each setter calls `configure_pipeline`, which re-configures the
> in-process pipeline (designing the chain at the ADC rate on a change, never inside a
> tick), broadcasts `Cmd.Configure` to the workers so every process agrees about what a
> sweep is, and re-captions the live view. Runs already finalized keep the verdict they were
> judged under.

One setter does something more:

| Setter | What it does |
|---|---|
| `set.Artifacts` | Clearing `Repeat` mid-schedule calls `Schedule.dropPendingMakeup()`. The queued make-up runs were appended on the old policy's authority; presenting them anyway would ignore the instruction just given. The run in progress is kept |

### Private state worth knowing about

| Property | Role |
|---|---|
| `LiveTimer` / `AuxTimer` | The two timers (Tags `MABR_LiveView`, `MABR_AuxView`) |
| `PendingLive` | What the fast tick leaves for the slow one: the sweeps already built (copy-on-write, a reference not a copy) |
| `LiveSnap` | What `liveSnapshot()` returns; cleared at run start and at run completion |
| `CurMetrics` | `numSweeps`, `numArtifacts`, `numClean`, `corr` of the run in progress |
| `CurRun`, `CurSeq`, `CurPol`, `CurOnsets` | Run index; stimulus, polarity and rendered onset at each presentation (`renderSpec`) |
| `CurStim`, `CurLabels`, `CurParams` | The run's stimuli (presentation order), their IDs, and their parameter table (`stimParams`) |
| `RunSerial` | Names each run to the compute workers — unique for the controller's lifetime, unlike the schedule index |
| `LastRunStimulus` | For Repeat; only ever set after a blocked run |
| `SelfTestActive`, `VerifiedAudioConfig` | The pre-flight check's suppression flag and cache |
| `FinalizeTimer`, `FinalizePending`, `FinalizeRunId` | Asynchronous finalization on the DSP worker |

## Events

| Event | Payload (`ProgStateEventData.Info`) | Fires |
|---|---|---|
| `StateChanged` | — (`.State`) | Program flow changed |
| `MetricsUpdated` | `CurMetrics` | Every **aux** tick (~2 Hz) once a sweep has been counted — not every live tick |
| `BlockReady` | `.block` | Once per stimulus recovered from the run, **whether or not it was saved** |
| `BlockSaved` | `.file` | Once per file written — only when the Session has an `OutputPath`: per stimulus for a `.abr`, per run for a `.stimlog` |
| `ScheduleComplete` | — | The whole schedule finished |
| `AlignmentChecked` | `.report` | After **every** recorded run, announced last |

> 💡 **`BlockReady` and `BlockSaved` are deliberately separate.** Viewers listen to
> `BlockReady`, so Preview (empty `OutputPath`) fills the trace organizer and the artifact
> tally exactly as a real run does, while nothing reaches disk. `BlockSaved` means "a file
> was written" — the extension says whether it was a `.abr` or a `.stimlog`.

## Public methods

| Method | What it does |
|---|---|
| `AcqController(cfg,testing,progressFcn,stimOnly,useCompute)` | Build the engine, the in-process pipeline, and (if `useCompute`) the compute workers. `stimOnly` only **names** the worker it launches. `useCompute` defaults to `false`; the pool must already be big enough (`App` sizes it through `mabr.pool`), and a failure to start the workers is logged, never fatal |
| `delete()` | Stops both timers and the finalize timeout, deletes the live view, the compute workers and the engine |
| `waitUntilReady(timeout)` | Waits for the engine (default 120 s); then, bounded at 60 s and never fatal, for the compute workers' handshake, and re-sends the configuration to them |
| `usingWorkerDSP()` | Is the live path currently served by the DSP worker? |
| `setStimuli(stimuli)` | Accepts a `StimulusSet` **or** the raw struct array; builds a fresh `Schedule` and clears `LastRunStimulus` |
| `setLivePlot(lp)` | Attach the live view and caption it with the filter chain in force |
| `start()` | Re-label the worker for the run's mode, verify the loop-back if needed, reset the schedule, begin the first run |
| `pauseAcq()` / `resumeAcq()` | Forwarded to the engine |
| `stopBlock()` | Finish the current block early and **advance** |
| `abort()` | Finish the current block early and **halt** the schedule |
| `noteContext()` | Where the session is right now, for stamping a note — see [Notes](#notes-and-the-acquisition-context) |
| `liveSnapshot()` | The sweeps of the run currently streaming, as of the last aux tick, or `[]` |
| `alignmentCheck(F)` | Hold a finished run against its plan; stores `LastAlignment` and raises `AlignmentChecked` |
| `canRepeat()` | True once a **blocked** run has completed |
| `repeatLastBlock()` | Append one more full run of that stimulus; restarts the plan if it had finished or been aborted |

`canRepeat()` is always false for an intermixed run: it has no single stimulus to repeat,
so `LastRunStimulus` is never set for one.

`repeatLastBlock` is the user's direct "run this again", as distinct from
`Schedule.appendMakeup` — it recovers nothing and is **not** bounded by `MakeupLimit`.

### `liveSnapshot()` fields

A **pull**, deliberately: an online-analysis window
([[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]]) refreshes at 1 Hz or slower
and there may be several, so they read this when ready rather than being pushed copies at
20 Hz.

| Field | Meaning |
|---|---|
| `Run` | Index of the run in the schedule |
| `SampleRate` | ADC rate of the sweeps |
| `Time` | `[1 × nSamples]` seconds re onset; **starts negative** (the pre-onset baseline) |
| `Sweeps` | `[nSweeps × nSamples]` volts, filtered by the display chain in force |
| `StimIndex` | `[1 × nSweeps]` stimulus behind each sweep |
| `Bad` | `[1 × nSweeps]` the artifact **preview** |
| `Stimuli`, `Labels` | The run's stimuli and their IDs |

It is `[]` whenever no run is streaming — cleared at `begin_current_run` and again at the
top of `on_block_completed`, before finalization, so a puller can never count a run's sweeps
twice. It is also `[]` for a run served by the DSP worker: there is no sweep matrix in the
GUI process to hand over, and the metrics worker serves the analysis windows instead.

## Static methods

| Method | What it does |
|---|---|
| `workerRole(stimOnly)` | `'acquisition'` or `'stimulus'` — the one place the mapping lives. `start()` calls `Engine.setRole` with it every run, since one worker is reused across runs that may switch modes |

## The run cycle

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PrepBlock : start()
    PrepBlock --> Acquire : Engine State.Acquire
    Acquire --> Acquire : live tick (20 Hz) + aux tick (2 Hz)
    Acquire --> BlockComplete : Engine BlockCompleted
    BlockComplete --> BlockComplete : waiting for the DSP worker's Finalize reply
    BlockComplete --> AdvanceBlock : after_finalize
    AdvanceBlock --> PrepBlock : Schedule.advance()
    AdvanceBlock --> SchedComplete : advance() == []
    BlockComplete --> Idle : abort() — HaltAfterBlock
    SchedComplete --> PrepBlock : repeatLastBlock() + resumeAt()
    Acquire --> Error : WorkerError
    SchedComplete --> [*]
```

`begin_current_run` renders the run (`Schedule.renderSpec`), captures `CurSeq`/`CurPol`/
`CurOnsets`, the run's stimuli and their parameters, tells the pipeline (`beginRun`) and the
compute workers (`runStart`, with the bank's metadata) what this run's onsets belong to, and
calls `Engine.prep` / `run`. In Test Mode it paces the loopback at one frame per
frame-duration so presentation happens at the requested rate (an explicit
`TestingFrameDelay` wins).

## Two timers, split by priority

Both are `fixedSpacing` with `BusyMode = 'drop'`, so a tick's period is measured from when
the previous one **returns** — every millisecond of low-priority work in the fast tick would
come straight off the live view's frame rate. With the progress monitor and an analysis
window open, that had taken the realized refresh from ~13 Hz to ~1 Hz; splitting the timers
restores it.

```mermaid
flowchart LR
    subgraph LIVE["LiveTimer — 0.05 s, poll and dispatch"]
        W{"usingWorkerDSP?"}
        W -- yes --> CL["Compute.live()<br/>(nothing new ⇒ return)"]
        W -- no --> PS["Pipeline.step(ring)"]
        CL --> U["LivePlot.updateStats"]
        PS --> U
        PS --> PL["PendingLive"]
        U --> AD{"blocked and advance_met?"}
        AD -- yes --> ST["Engine.stop()"]
    end
    subgraph AUX["AuxTimer — AuxPeriod (0.5 s)"]
        PL --> SN["LiveSnap (liveSnapshot)"]
        SN --> MU["notify MetricsUpdated"]
    end
```

- **`live_tick_body`** takes the run's statistics from the DSP worker or from its own
  pipeline — the same struct either way — updates `CurMetrics`, feeds the live view
  (`updateStats` with `live_info` plus `.target`), leaves the sweeps in `PendingLive` (only
  when they are in this process), and checks the early stop. A worker that dies mid-run is
  covered on the next tick, since the in-process pipeline has been following the run too.
- **`aux_tick_body`** recomputes nothing: it builds `LiveSnap` from `PendingLive` and raises
  `MetricsUpdated`, which the progress monitor and the Run panel readouts ride.
- `PendingLive` is dropped by `stop_timer` and at `begin_current_run`, so a finished run
  cannot be served to a puller after the fact.

`live_info` attributes each sweep to a stimulus: the *k*-th recovered onset is the *k*-th
presentation the schedule ordered — the same pairing finalization makes — which is why the
live means and the saved blocks agree. It carries `StimIndex`, `Stimuli`, `Labels`,
`Params` (from `stimParams`, which tabulates the **whole bank** with
`StimulusSet.paramTable` and takes this run's rows, `Varying` included, so a blocked run's
label still names its parameters) and `Intermixed` (from `Schedule.isIntermixed`; the live
view no longer uses it).

`advance_met` builds the canonical context (`mabr.stim.advance.context` is the authoritative
field list) with `numSweeps` = the **clean** count, `numTotal`, `numArtifacts`, `corr`, and
`elapsedSeconds` since the run began, and hands it to `AdvanceFcn`. A criterion asking for
512 sweeps means 512 clean ones.

## `verifyTimingLoop` — the pre-flight check

A broken or mis-mapped loop-back cable is, per [[Troubleshooting]], **the most common rig
problem**. Without a check, it shows up as a whole block streaming and finalization finding
zero onsets.

So `start()` first streams a synthetic **timing-only** block (no signal, three 8-sample unit
pulses 20 ms apart) through the real `Engine.prep`/`run` path — at the selected `Device` —
waits up to 5 s for it to complete, and confirms at least one pulse comes back on the timing
input channel. Failure raises `mabr:ui:AcqController:timingNotDetected` immediately.

Three details make it safe:

- **`SelfTestActive`** suppresses `on_engine_state` / `on_block_completed` for the duration,
  so the synthetic block never touches `ProgState`, the timers, or finalization / Schedule /
  Session bookkeeping. The next `Run`'s ring reset discards it.
- **It runs unconditionally, including in Test Mode.** `worker_loop`'s loopback branch
  passes the timing column straight through, so it trivially passes there while exercising
  the identical code path.
- **The result is cached against the audio config**, not for the controller's lifetime.
  `VerifiedAudioConfig` holds the `Device` / `PlayerChannels` / `RecorderChannels` last
  confirmed, so the check re-runs whenever those change between runs on the same controller
  — and is skipped otherwise.

It is **skipped entirely under stimulation-only**: there is no input to loop back to.

## Finalization: `Pipeline.finalize` + `assemble_blocks`

```mermaid
flowchart TB
    A["Engine BlockCompleted"] --> W{"usingWorkerDSP and<br/>Compute.finalize(...)?"}
    W -- yes --> P["FinalizePending; arm timeout;<br/>return (GUI stays responsive)"]
    P --> R["on_finalized(reply)"]
    P --> T["on_finalize_timeout<br/>→ reportStall, finalize here"]
    W -- no --> H["finalize_here → finalize_run"]
    T --> H
    H --> F["Pipeline.finalize(ring, CurSeq)<br/>onsets · resample · split · filter · judge"]
    F --> AB["assemble_blocks(F)"]
    R --> AB
    AB --> E["emit_blocks:<br/>BlockReady… BlockSaved… then alignmentCheck"]
    E --> AF["after_finalize: halt, advance, or complete"]
```

`finalize_run` is two halves. **`Pipeline.finalize`** is the DSP — read the ring, recover the
onsets, resample to the ADC rate, split by stimulus (homogeneous run: the continuous trace;
intermixed: each stimulus's sweep windows concatenated), filter, judge artifacts — returning
plain `parts` that can cross a process boundary. **`assemble_blocks`** is everything only the
GUI process can do:

- a `mabr.data.Recording` per part carrying the **raw** trace, with the filtered trace
  adopted through `Recording.withProcessed` (no consumer of a `Block` filters again) and
  `IsArtifact` from the part's flags;
- a `mabr.data.Block` with `TestMode`, `AmplifierGain` (the gain the parts were made with),
  `SweepPolarity` (per-sweep, truncated with the sequence on an early stop), and the rig
  notebook (`Session.noteRecord()`), then `computeMetrics`;
- `Session.addBlock`, a condition handed to the metrics worker (`ConditionStore.fromBlock`),
  and `mabr.data.io.writeABR` when the Session has an `OutputPath`;
- `Schedule.recordRun`, and `Schedule.appendMakeup(lost)` when `Artifacts.Repeat` is set and
  sweeps were lost.

One `Block` and one `.abr` per stimulus present, so the on-disk unit stays
one-file-per-condition however the run was ordered.

With a DSP worker, finalization is **asynchronous**: `on_block_completed` sends `Finalize` and
returns with `ProgState` in `BlockComplete`. The reply (`on_finalized`) or a single-shot timeout
(`FinalizeTimeout` + `Engine.head()/2e6` s, Tag `MABR_Finalize`) moves the plan on; on
timeout, or a reply carrying an error, the run is finalized here from the ring — which nothing
overwrites until the next `Run` — and the worker is reported as stalled. `FinalizeRunId`
makes a late reply for a run already finalized here harmless, and `start()` refuses
(`mabr:ui:AcqController:finalizing`) while one is pending.

## `alignmentCheck` — is each sweep the presentation it claims to be?

Run after **every** recorded run, from `emit_blocks` — *after* the `BlockReady`/`BlockSaved`
notifications, because those write the status line and would otherwise overwrite a
misaligned verdict within milliseconds. `F` is `Pipeline.finalize`'s output from whichever
process produced it.

1. **Onsets.** `mabr.metrics.alignment_report(CurOnsets, F.OnsetsAll, tol)` holds the
   rendered onsets against the recovered ones: a constant `Offset` is a cable, `Jitter` is the
   fault, `Extra` counts spurious pulses, `Truncated` is an early stop rather than a defect.
2. **Waveforms (Test Mode only).** `compare_waveforms` reads the ring at each recovered onset
   and compares it with that presentation's stimulus times its polarity (tolerance `1e-3`
   against ~1e-6 loopback dither). A mismatch overrules the onset verdict.

| Mode | Onset tolerance |
|---|---|
| Test Mode | **0** samples — nothing is being measured, so one sample of drift is a defect |
| Rig | **50 µs** (`round(50e-6·DACSampleRate)`, at least 1) — the same line `verify_timing_loopback`'s `MaxJitter` draws |

The report adds `Tolerance`, `Run`, `TestMode`, and the waveform fields `MaxError`,
`NumWaveforms`, `WaveformsMatch` — present in every report (`NaN`/`0`/`false` = "not compared
here"), so consumers read one shape. An aligned run logs at level 1; a misaligned one at
level 0 in red. The report is kept in `LastAlignment` and carried by `AlignmentChecked`. A
failing check is logged and never costs the run its data. See [[Test Mode]].

## Stimulation-only

`Schedule.StimulationOnly` removes the recording half of all of the above:

| Normally | Under stimulation-only |
|---|---|
| `verifyTimingLoop` runs | skipped |
| both timers run | never started |
| finalization builds Blocks | skipped entirely — **no `Block`, no `BlockReady`, no `.abr`**, no alignment check |
| — | `log_stim_run` writes one `.stimlog` per run |
| `LivePlot` attached | none |
| worker role `'acquisition'` | `'stimulus'` |

The schedule-advance tail (`after_finalize`) runs as always, so the plan drives itself to
`SchedComplete`.

**What is not dropped is the record of what was played.** `log_stim_run` writes every
presentation in play order — stimulus index, polarity, onset sample — plus the run and
subject, device, sample rate and player channels, the strategy (`Schedule.strategyLabel()`,
so a custom strategy is named), the ISI settings, the bank's IDs and metadata, and the rig
notebook. The onsets are the **rendered** ones (`CurOnsets`): there is no input to recover
them from, and the same play matrix carries a timing pulse at every one of them.

It is honest about early stops: `Engine.LastStream` says how many play-matrix samples
actually went out, so a run cut short writes the whole plan with the unreached presentations
flagged `Presented = false` (by `mabr.data.io.buildStimLog`). `Schedule.recordRun` is fed the
presented counts, and `BlockSaved` fires for the file.

Covered by `tests/verify_stimulation_only.m`.

## Notes and the acquisition context

`noteContext()` is what [[mabr.ui.App|mabr.ui.App-Class-Reference]] points
`mabr.data.SessionNotes.ContextFcn` at:

| Field | Value |
|---|---|
| `Running` | `true` only in `PrepBlock` or `Acquire` with a run under way |
| `Run`, `NumRuns` | The current run and the plan's length — `NaN` when not running |
| `Sweep` | `CurMetrics.numSweeps` within the current run — `NaN` when not running, and in stimulation-only mode |
| `State` | `char(State)` |

`NaN` rather than the last run's number, because a note typed between runs belongs to no
run. The other direction: `assemble_blocks` copies the notebook onto every `Block` and
`log_stim_run` into every `.stimlog`.

## Error identifiers

| Identifier | Raised by |
|---|---|
| `mabr:ui:AcqController:noStimuli` | `start()` before `setStimuli` |
| `mabr:ui:AcqController:emptySchedule` | `start()` with every repetition at 0 |
| `mabr:ui:AcqController:finalizing` | `start()` while the DSP worker is still finalizing the previous run |
| `mabr:ui:AcqController:timingNotDetected` | `start()` when the pre-flight loop-back check finds no pulse |
| `mabr:ui:AcqController:noRepeat` | `repeatLastBlock()` with nothing to repeat |

## Usage

```matlab
cfg = mabr.Config;
c   = mabr.ui.AcqController(cfg, true);      % Test Mode, in-process DSP
c.waitUntilReady(120);

c.setStimuli(mabr.stim.demoStimuli());
c.Schedule.Strategy       = 'blocked';
c.Schedule.Repetitions(:) = 256;
c.Schedule.build();

c.Session.OutputPath = '';                   % record without saving
c.Filters   = mabr.FilterPolicy;
c.Artifacts = mabr.ArtifactPolicy('voltage', 0.05, true);

lh = [event.listener(c,'BlockReady',       @(~,e) disp(e.Info.block.Label)); ...
      event.listener(c,'AlignmentChecked', @(~,e) disp(e.Info.report.Summary))];

c.start();
```

Stop early, or bail out:

```matlab
c.stopBlock();     % finish this block, advance
c.abort();         % finish this block, halt the schedule
if c.canRepeat(), c.repeatLastBlock(); end
c.AuxPeriod = 1;   % a slow machine: serve the low-priority views at 1 Hz
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — the worker it drives
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — every computation from recorded samples
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the optional DSP and metrics workers
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — the plan it walks
- [[mabr.ui.ProgState|mabr.ui.ProgState-Class-Reference]] — the state machine
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]] — what the live tick feeds
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — what pulls `liveSnapshot`
- [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — what `noteContext` stamps
- [[mabr.metrics|mabr.metrics-Class-Reference]] — `alignment_report`
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]], [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]]
- [[Running an Experiment]] · [[Compute Workers]] · [[Test Mode]] · [[Special Modes]] · [[Troubleshooting]]
