# 🏛️ Architecture

> **Track:** 🛠️ Developer · The shape of the system and the reasoning behind its boundaries.

MABR does one job: play a pre-computed stimulus, record the response in lock-step, and save the result in a form the analysis pipeline can read. Everything is arranged around that.

```mermaid
flowchart TB
    EXT["external stimulus package<br/>(stimgen, or your own)"]

    subgraph CLIENT["MATLAB GUI process — draws and decides"]
        STIM["+stim<br/>what to play, in what order<br/>(Schedule → PlayPlan)"]
        CTRL["+ui/AcqController<br/>the program"]
        VIEWS["+ui views<br/>LivePlot · MetricPlot · ProgressMonitor"]
        DATA["+data<br/>Recording → Block → Session"]
    end

    subgraph ACQ["acquisition worker (high priority)"]
        LOOP["+acq/worker_loop<br/>owns the audio device"]
    end

    subgraph COMP["compute workers (optional)"]
        DSP["DSP worker (below normal)<br/>+compute/Pipeline"]
        MET["metrics worker (idle)<br/>+compute/Pipeline + evaluateJobs"]
    end

    RING["memory-mapped ring buffer<br/>(shared memory)"]
    PUB["publish buffers<br/>compute_live / _metrics / _requests.dat"]
    ANA["abr_analysis/ and +analysis<br/>offline, separate"]

    EXT -->|calibrated waveforms| STIM
    STIM -->|"PlayPlan (waveforms + onsets)"| CTRL
    CTRL -->|commands| LOOP
    LOOP -->|state + events| CTRL
    LOOP -.->|recorded samples| RING
    RING -.->|read-only| DSP
    RING -.->|read-only| MET
    RING -.->|"read-only (no-worker fallback)"| CTRL
    CTRL -->|"Configure / RunStart / Finalize"| DSP
    DSP -.->|live statistics| PUB
    MET -.->|metric values| PUB
    PUB -.->|polled| VIEWS
    CTRL --> DATA
    DATA -->|".abr"| ANA
```

> 🔑 **Messages for control, memory maps for bulk data, and nothing else shared.**
>
> **Control and state travel as messages** over parallel queues. **Recorded samples travel through one memory-mapped ring buffer**, written by the acquisition worker and read-only everywhere else; **computed results travel through double-buffered memory maps** written by whichever compute worker owns them. There is no third kind of path, no shared configuration file, and no polled command memmap.

Everything runs on one parallel pool, sized once by `mabr.pool` before the first worker launches: one worker with the compute workers off, three with them on (the default). Details of each side: [[Acquisition Engine]] and [[Compute Workers]].

## The seam: two channels and one block

The two halves meet at a deliberately narrow interface. The client never touches the audio device and the worker never touches the GUI; everything between them is a queue message or a memory-map read. One block, with the compute workers on, looks like this:

```mermaid
sequenceDiagram
    participant C as AcqController (GUI process)
    participant W as worker_loop (acquisition worker)
    participant R as ring buffer (shared memory)
    participant D as compute_loop('dsp') (DSP worker)

    C->>W: Cmd.Prep + render spec (a PlayPlan: the run's waveforms, onsets, indices, polarities)
    Note over W: Open or rebuild the audio device.<br/>Nothing streams yet.
    W-->>C: State.Ready
    C->>D: Cmd.RunStart (RunId, StimIndex, Stimuli, Labels)
    C->>W: Cmd.Run — go
    W-->>C: State.Acquire
    Note over W: Synthesize each frame from the plan,<br/>play + record it, write ch1/ch2 to the ring,<br/>poll the command queue every frame.
    W->>R: one frame of samples, 1024 at a time
    R-->>D: new samples since its cursor
    Note over D: Every 50 ms: extract sweeps, filter the new ones,<br/>preview artifacts, correlate, per-condition mean/SD/n.<br/>Publish to compute_live.dat.
    Note over C: LiveTimer (~20 Hz) polls the published statistics,<br/>redraws the live view, evaluates the advance criterion.<br/>AuxTimer (~2 Hz) feeds the progress tally and Run panel.
    C->>W: Cmd.Stop — advance criterion met (optional)
    W-->>C: 'streamed' — how many samples actually went out
    W-->>C: State.Completed
    C->>D: Cmd.Finalize (RunId, StimIndex)
    Note over D: Read the whole block, recover onsets, resample,<br/>split by stimulus, filter, judge artifacts.
    D-->>C: 'finalized' + plain parts
    Note over C: assemble_blocks: build one Block and one .abr per stimulus,<br/>run the alignment check, fire BlockReady, advance the plan.
```

With the compute workers off, the DSP worker's lane folds into the controller: the live tick steps the controller's own `mabr.compute.Pipeline` over the ring, and finalization runs in-process. It is the **same object** either way, which is what keeps the two paths bit-identical.

The client says *what* to play and *when a block may start or stop*; the acquisition worker owns everything between the go signal and the completion state, on the audio device's own clock. Three properties of that picture are load-bearing:

- **The command poll happens every frame**, not between blocks. That is what makes the online advance criterion real: a criterion that fires in the GUI process stops the block within one frame (`Config.frameLength` = 1024 samples). The legacy design documented outright that this was *"NOT CURRENTLY POSSIBLE"*.
- **The client is never in the audio path.** A slow redraw or a stalled tick costs a late live update, never a gap in the recording — the worker streams against the device clock regardless of what the GUI is doing.
- **No whole play matrix exists anywhere.** `Schedule.renderSpec` describes a run as a [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]] and the worker synthesizes each frame from it (`PlayPlan.range`) as the device is ready. A run costs the GUI process and the `Prep` message the size of its *bank*, not its duration — a run filling the ring used to be a 512 MB matrix allocated in the GUI and serialized through the queue.

## The boundaries — and why they are where they are

### MABR does not generate or calibrate stimuli

An external package supplies pre-computed, calibrated waveforms through the [[StimulusSet contract|Stimulus Pipeline]] — a struct array in which each entry is **one presentation** (`signal` + `ID`). This is the single most important boundary in the system: it keeps acoustic calibration — rig-specific, time-varying, needing its own validation — out of the acquisition path entirely.

**stimgen** fills that role as an optional submodule, but it does not move the boundary — it sits on the far side of it. `mabr.stim.fromStimgen` converts a stimgen bank into the same struct array any other source would supply, and nothing downstream of `StimulusSet` knows which it got. The dependency is optional in both directions: MABR passes its test suite without stimgen, and stimgen has no idea MABR exists.

Calibration crosses the boundary in the one direction that has to work: **stimgen measures the speaker, MABR provides the speaker.** `mabr.stim.CalibrationAdapter` implements stimgen's two-method `HwAdapter` contract (`sample_rate`, `play_and_record`) against MABR's ASIO device and channel map, so a calibration describes the signal chain the experiment actually uses. MABR deliberately does *not* implement stimgen's `HardwareHost` — that is a TDT/RPvds playback protocol, and playback belongs to MABR's own worker.

### MABR owns presentation entirely

The boundary is drawn at *what the sound is*, not *when it is played*. ISI (fixed or randomized), repetition counts, ordering strategy (five built-ins, or a [[custom strategy|Extending MABR]] of your own), and polarity alternation are all decided by `mabr.stim.Schedule` from operator settings. A stimulus package that also chose timing would make experimental design a property of a calibration artifact — exactly backwards. This is why `fromStimgen` deliberately **drops** stimgen's ISI/ordering fields on import.

### MABR owns the timing-pulse channel

The plan synthesizes one unit pulse over each presentation and plays it on the second output channel alongside the signal. The pulse is recorded back on the second input channel, and **sweep extraction keys off the recorded pulses** — so sweeps are cut where stimuli actually played, not where they were nominally scheduled. Clock drift, driver latency, and ISI jitter all cancel out of the analysis by construction. This is also why a broken loop-back cable is a refuse-to-start error rather than a mystery (see the timing self-test in [[Acquisition Engine]]), and why every recorded run ends with an **alignment check** holding the recovered onsets against the rendered ones.

### One sample rate, chosen once

The device rate is a setting (`mabr.AudioSettings.SampleRate`) and every other rate is derived from it: stimuli must already be rendered at it (`StimulusSet` refuses any other), the ring buffer is clocked at it, and the analysis/storage rate is it divided by a whole number (`Config.decimationFor`). Changing it builds a new `mabr.Config`, re-renders the bank from its own source, and rebuilds the controller — never a Config mutated in one place while the rest of the toolbox believes another clock.

### One file per condition, whatever the ordering

A run may intermix stimuli, so `Schedule.renderSpec` records which stimulus fired at each onset (`StimulusIndex`). Finalization pairs recorded onsets with that sequence and de-interleaves at save time — the offline pipeline never learns that interleaving happened.

### Offline analysis is a separate program

`abr_analysis/` is function-based, authored separately, and untouched by the rewrite; the [[Offline Analysis Classes]] (`+mabr/+analysis`) are its object-oriented counterpart over the same files. The coupling is the `.abr` format and filename convention — documented in [[Data Model and File Formats]] and **enforced by `verify_data_roundtrip`**.

## Program flow 🚦

One explicit state enum, [[mabr.ui.ProgState|mabr.ui.ProgState-Class-Reference]], drives the schedule:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PrepBlock : start()
    PrepBlock --> Acquire : worker reports Acquire
    Acquire --> BlockComplete : plan exhausted / stopBlock() / abort()
    BlockComplete --> BlockComplete : waiting on the DSP worker's 'finalized' (or its timeout)
    BlockComplete --> AdvanceBlock : blocks assembled (or .stimlog written)
    AdvanceBlock --> PrepBlock : Schedule.advance() returned a run
    AdvanceBlock --> SchedComplete : advance() returned []
    SchedComplete --> PrepBlock : repeatLastBlock()
    Acquire --> Error : WorkerError
    Error --> Idle
```

Transitions are driven by engine events and user actions. No global state, no polling of shared memory for control. With a DSP worker, `BlockComplete` is a genuine waiting state: `on_block_completed` sends `Finalize` and returns at once, and the tail runs on the reply — or on a single-shot timeout (`FinalizeTimeout` plus a per-sample allowance), in which case the run is finalized in the GUI process from the ring buffer, which nothing overwrites until the next `Run`. The GUI stays responsive across the block boundary either way.

`AcqController` runs **two timers**, split by priority, and both are `fixedSpacing` with `BusyMode='drop'`:

| Timer | Period | Carries |
| --- | --- | --- |
| `LiveTimer` | 50 ms (~20 Hz) | Poll the published statistics (or step the in-process pipeline), `LivePlot.updateStats`, the advance criterion |
| `AuxTimer` | `AuxPeriod`, 0.5 s (~2 Hz) | The `liveSnapshot` cache the analysis windows pull, and the `MetricsUpdated` event the progress tally and Run panel ride |

The split is load-bearing: a `fixedSpacing` period is measured from when the previous tick *returns*, so every millisecond of low-priority work in the fast tick came straight off the live view's frame rate. With the progress monitor and an analysis window open it had taken the realized refresh from ~13 Hz to ~1 Hz. Nothing on the aux timer recomputes anything — the fast tick leaves its already-built sweeps in `PendingLive` for it.

`AcqController` is the program; `App` is one view of it (and is deliberately dumb — it forwards button presses and repaints labels from events, holding no acquisition state of its own). The controller's events — `StateChanged`, `MetricsUpdated`, `BlockReady`, `BlockSaved`, `ScheduleComplete`, `AlignmentChecked` — are the whole integration surface for a different front end: see [[Extending MABR]].

## The modes that change what a run is

Two settings on `mabr.AudioSettings` change the program rather than the device, and both are marked wherever a run can be seen:

- **[[Test Mode]]** (`Testing`, default on) opens no device; the worker copies each frame of the stimulus straight into the ring buffer, signal and timing columns alike. Because the samples at an onset are then by construction the samples the plan put there, a Test Mode run checks the correspondence everything else rests on — and it is otherwise a **full** run, so every block and `.abr` it produces carries `TestMode = true`.
- **Stimulation only** (`StimulationOnly`) plays the signal and the timing pulse and records **nothing**: an output-only device, no loop-back check, no live timer, no `Block`, no `.abr` — only a `.stimlog` per run recording what was presented. The worker is re-labelled the *stimulus* worker (`Engine.Role`) so the log never calls it an acquisition worker.

## The data model, briefly

`Recording` (value, one channel + sweep bookkeeping, cycle-free) → `Block` (value, one condition's result) → `Session` (handle, the queue and results), with a `SessionNotes` rig notebook saved whole into every file. Filtering is explicit and opt-in; artifact flags mark but never delete. Full detail: [[Data Model and File Formats]].

## Metrics as pure functions

Anything computed from sweeps lives in `+metrics` as a small pure function — `find_timing_onsets`, `extract_sweeps`, `partition_corr`, `mean_pairwise_corr`, `snr`, `rms_metric`, `find_peaks`, `detect_artifacts`, `error_band`/`band_from_stats`, `alignment_report`. `mabr.compute.Pipeline`, `Block.computeMetrics` and the online metrics in `+metrics/+online` call the *same functions*, so live and final numbers cannot disagree. The one impure-looking case, `extract_sweeps`, reads the ring buffer but takes its cursor as explicit in/out state — deterministic and testable.

## What this replaced 🪦

The legacy design ran acquisition in a second `matlab.exe` spawned via `system(...)`. Every channel in the diagram above had a cruder counterpart:

| Concern | Legacy | Now |
| --- | --- | --- |
| Starting the second process | `system('matlab.exe …')` | `parfeval` onto a warm pool worker |
| Is it still alive? | WMIC PID polling | the future itself, plus `WorkerError` events and the compute watchdog |
| Process priority | `wmic` | .NET `System.Diagnostics.Process.PriorityClass` (`Engine.set_priority`) |
| Configuration handoff | `info.mat` on disk | the render spec, as a queue message |
| The stimulus | `dac.wav` on disk | a `PlayPlan` in the `Cmd.Prep` payload, synthesized frame by frame |
| Commands and state | multiplexed through a `mabr_com.dat` memmap | typed enums over parallel queues |
| Waiting for anything | `while … pause(0.01)` busy-waits | events, and two view timers |
| Stopping a block early | documented as *"NOT CURRENTLY POSSIBLE"* | the per-frame command poll |

The `+abr` package was retired at cutover; git history keeps it recoverable.

---

⬅️ [[Developer Guide]] · ➡️ Next: [[Acquisition Engine]]
