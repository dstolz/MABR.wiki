# 🏛️ Architecture

> **Track:** 🛠️ Developer · The shape of the system and the reasoning behind its boundaries.

MABR does one job: play a pre-computed stimulus, record the response in lock-step, and save the result in a form the analysis pipeline can read. Everything is arranged around that.

```mermaid
flowchart TB
    EXT["external stimulus package<br/>(not part of MABR)"]

    subgraph CLIENT["MATLAB GUI process"]
        STIM["+stim<br/>what to play, in what order"]
        CTRL["+ui/AcqController<br/>the program"]
        DATA["+data<br/>Recording → Block → Session"]
    end

    subgraph WORKER["parallel-pool worker"]
        LOOP["+acq/worker_loop<br/>owns the audio device"]
    end

    RING["memory-mapped ring buffer<br/>(shared memory)"]
    ANA["abr_analysis/<br/>separate, function-based, unchanged"]

    EXT -->|calibrated waveforms| STIM
    STIM -->|"play matrix (signal + timing)"| CTRL
    CTRL -->|commands| LOOP
    LOOP -->|state + events| CTRL
    LOOP -.->|recorded samples| RING
    RING -.->|read-only view| CTRL
    CTRL --> DATA
    DATA -->|".abr"| ANA
```

> 🔑 **Two processes, two channels, and nothing else shared.**
>
> **Control and state travel as messages** over parallel queues. **Bulk sample data travels through one memory-mapped ring buffer**, written by the worker and read-only on the client. There is no third path, no shared configuration file, and no polled command memmap.

Details of the right-hand side: [[Acquisition Engine]].

## The seam: two channels and one block

The two halves meet at a deliberately narrow interface. The client never touches the audio device and the worker never touches the GUI; everything between them is a queue message or a ring-buffer read. One block looks like this:

```mermaid
sequenceDiagram
    participant C as AcqController (GUI process)
    participant R as ring buffer (shared memory)
    participant W as worker_loop (pool worker)

    C->>W: Cmd.Prep + render spec (the whole play matrix)
    Note over W: Open or rebuild the audio device.<br/>Nothing streams yet.
    W-->>C: State.Ready
    C->>W: Cmd.Run — go
    W-->>C: State.Acquire
    Note over W: The block streams here, frame by frame.<br/>Write recorded ch1/ch2 to the ring buffer,<br/>poll the command queue every frame.
    W->>R: one frame of samples, 1024 at a time
    Note over C: A ~20 Hz timer reads the ring buffer,<br/>cuts sweeps at the recorded timing pulses,<br/>filters, previews artifacts, redraws the live view,<br/>and evaluates the advance criterion.
    R-->>C: new samples since the last cursor
    C->>W: Cmd.Stop — advance criterion met (optional)
    W-->>C: 'streamed' — how many samples actually went out
    W-->>C: State.Completed
    Note over C: finalize_run: pair onsets with the run sequence,<br/>de-interleave, judge artifacts, build one Block<br/>and one .abr per stimulus, fire BlockReady.
```

The client says *what* to play and *when a block may start or stop*; the worker owns everything between the go signal and the completion state, on the audio device's own clock. Two properties of that picture are load-bearing:

- **The command poll happens every frame**, not between blocks. That is what makes the online advance criterion real: a criterion that fires in the GUI process stops the block within one frame (`Config.frameLength` = 1024 samples). The legacy design documented outright that this was *"NOT CURRENTLY POSSIBLE"*.
- **The client is never in the audio path.** A slow redraw or a stalled tick costs a late live update, never a gap in the recording — the worker streams against the device clock regardless of what the GUI is doing.

## The boundaries — and why they are where they are

### MABR does not generate or calibrate stimuli

An external package supplies pre-computed, calibrated waveforms through the [[StimulusSet contract|Stimulus Pipeline]] — a struct array in which each entry is **one presentation** (`signal` + `ID`). This is the single most important boundary in the system: it keeps acoustic calibration — rig-specific, time-varying, needing its own validation — out of the acquisition path entirely.

**stimgen** fills that role as an optional submodule, but it does not move the boundary — it sits on the far side of it. `mabr.stim.fromStimgen` converts a stimgen bank into the same struct array any other source would supply, and nothing downstream of `StimulusSet` knows which it got. The dependency is optional in both directions: MABR passes its test suite without stimgen, and stimgen has no idea MABR exists.

Calibration crosses the boundary in the one direction that has to work: **stimgen measures the speaker, MABR provides the speaker.** `mabr.stim.CalibrationAdapter` implements stimgen's two-method `HwAdapter` contract (`sample_rate`, `play_and_record`) against MABR's ASIO device and channel map, so a calibration describes the signal chain the experiment actually uses. MABR deliberately does *not* implement stimgen's `HardwareHost` — that is a TDT/RPvds playback protocol, and playback belongs to MABR's own worker.

### MABR owns presentation entirely

The boundary is drawn at *what the sound is*, not *when it is played*. ISI (fixed or randomized), repetition counts, ordering strategy, and polarity alternation are all decided by `mabr.stim.Schedule` from operator settings. A stimulus package that also chose timing would make experimental design a property of a calibration artifact — exactly backwards. This is why `fromStimgen` deliberately **drops** stimgen's ISI/ordering fields on import.

### MABR owns the timing-pulse channel

`Schedule` synthesizes one unit pulse per onset and pairs it with the signal to form the 2-channel play matrix. The pulse is recorded back on the second input channel, and **sweep extraction keys off the recorded pulses** — so sweeps are cut where stimuli actually played, not where they were nominally scheduled. Clock drift, driver latency, and ISI jitter all cancel out of the analysis by construction. This is also why a broken loop-back cable is a refuse-to-start error rather than a mystery: see the timing self-test in [[Acquisition Engine]].

### One file per condition, whatever the ordering

A run may intermix stimuli, so `Schedule.renderSpec` records which stimulus fired at each onset (`StimulusIndex`). `AcqController.finalize_run` pairs recorded onsets with that sequence and de-interleaves at save time — the offline pipeline never learns that interleaving happened.

### Offline analysis is a separate program

`abr_analysis/` is function-based, authored separately, and untouched by the rewrite. The coupling is the `.abr` format and filename convention — documented in [[Data Model and File Formats]] and **enforced by `verify_data_roundtrip`**.

## Program flow 🚦

One explicit state enum, `mabr.ui.ProgState`, drives the schedule:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PrepBlock : start()
    PrepBlock --> Acquire : worker reports Acquire
    Acquire --> BlockComplete : matrix exhausted / stopBlock() / abort()
    BlockComplete --> AdvanceBlock : finalize_run
    AdvanceBlock --> PrepBlock : Schedule.advance() returned a run
    AdvanceBlock --> SchedComplete : advance() returned []
    SchedComplete --> PrepBlock : repeatLastBlock()
    Acquire --> Error : WorkerError
    Error --> Idle
```

Transitions are driven by engine events and user actions. No global state, no polling of shared memory. `AcqController` runs exactly **one timer** (~20 Hz), and it exists only to refresh the live view and evaluate the advance criterion.

`AcqController` is the program; `App` is one view of it (and is deliberately dumb — it forwards button presses and repaints labels from events, holding no acquisition state of its own). The controller's events — `StateChanged`, `MetricsUpdated`, `BlockReady`, `BlockSaved`, `ScheduleComplete` — are the whole integration surface for a different front end: see [[Extending MABR]].

## The data model, briefly

`Recording` (value, one channel + sweep bookkeeping, cycle-free) → `Block` (value, one condition's result) → `Session` (handle, the queue and results). Filtering is explicit and opt-in; artifact flags mark but never delete. Full detail: [[Data Model and File Formats]].

## Metrics as pure functions

Anything computed from sweeps lives in `+metrics` as a small pure function — `find_timing_onsets`, `extract_sweeps`, `partition_corr`, `mean_pairwise_corr`, `snr`, `rms_metric`, `find_peaks`, `detect_artifacts`. `Block.computeMetrics` and the live tick call the *same functions*, so live and final numbers cannot disagree. The one impure-looking case, `extract_sweeps`, reads the ring buffer but takes its cursor as explicit in/out state — deterministic and testable.

## What this replaced 🪦

The legacy design ran acquisition in a second `matlab.exe` spawned via `system(...)`. Every channel in the diagram above had a cruder counterpart:

| Concern | Legacy | Now |
| --- | --- | --- |
| Starting the second process | `system('matlab.exe …')` | `parfeval` onto a warm pool worker |
| Is it still alive? | WMIC PID polling | the future itself, plus `WorkerError` events |
| Configuration handoff | `info.mat` on disk | the render spec, as a queue message |
| The stimulus | `dac.wav` on disk | the play matrix, in the `Cmd.Prep` payload |
| Commands and state | multiplexed through a `mabr_com.dat` memmap | two typed enums over parallel queues |
| Waiting for anything | `while … pause(0.01)` busy-waits | events, and one 20 Hz view timer |
| Stopping a block early | documented as *"NOT CURRENTLY POSSIBLE"* | the per-frame command poll |

The `+abr` package was retired at cutover; git history and the `master` branch keep it recoverable.

---

➡️ Next: [[Acquisition Engine]]
