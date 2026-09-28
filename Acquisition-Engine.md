# ⚙️ Acquisition Engine

> **Track:** 🛠️ Developer · `+mabr/+acq/` — the load-bearing subsystem.

Acquisition runs on a **parallel-pool worker**, launched once per session with `parfeval` and kept warm along with its audio device. Control and state flow over **parallel queues**; recorded samples flow through **one** memory-mapped ring buffer. The signal processing done *on* those samples is a separate subsystem with its own optional workers — see [[Compute Workers]].

```mermaid
flowchart LR
    subgraph GUI["GUI process"]
        ENG["mabr.acq.Engine<br/>send_cmd · on_worker_message"]
        RO["RingBuffer (read-only)"]
    end
    subgraph WK["acquisition worker (high priority)"]
        LOOP["mabr.acq.worker_loop<br/>poll(cmdQueue,0) every frame"]
        DEV["audioPlayerRecorder<br/>(audioDeviceWriter when stimulation-only;<br/>none in Test Mode)"]
        RW["RingBuffer (writable)"]
    end
    FILES["ring_signal.dat · ring_timing.dat · ring_header.dat<br/>(.runtime_data/)"]

    ENG -->|"PollableDataQueue: Cmd messages"| LOOP
    LOOP -->|"DataQueue: handshake / state / streamed / error"| ENG
    LOOP --- DEV
    LOOP --> RW
    RW -.-> FILES
    FILES -.-> RO
```

## Components

**[[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]]** (client, GUI process) — reuses (or starts) the pool, launches the worker, owns the read-only ring-buffer view, and turns worker messages into MATLAB **events** via a `DataQueue` `afterEach` callback. No busy-waits anywhere; the only bounded wait is the one-time startup handshake (`waitUntilReady`).

| Event | Payload |
| --- | --- |
| `StateChanged` | `.State` (a `mabr.acq.State`), via `StateEventData` |
| `BlockCompleted` | the current block finished or was stopped — edge-triggered against the previous state, so a repeated `Completed` cannot advance the schedule twice |
| `WorkerError` | `.Identifier` / `.Message` |

**`mabr.acq.worker_loop`** (runs **on** the worker) — owns the audio device, **synthesizes the stimulus frame by frame** from the [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]] the `Prep` message carries (`PlayPlan.range(i,hi)` per `Config.frameLength` = 1024-sample frame), writes recorded ch1/ch2 into the ring buffer, and polls a `PollableDataQueue` **every frame** for commands. That per-frame poll is the load-bearing property: a criterion evaluated in the GUI process can stop a block within one frame of firing. `PlayPlan.fromSpec` is the one place it decides between a plan and the explicit `PlayMatrix` a hand-built block (the timing self-test, the tests) still carries.

**[[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]]** — a **true circular buffer** over the memmap surface: `ring_signal.dat` + `ring_timing.dat` (each `maxInputBufferLength` = 2²⁶ `single` samples) plus a small `ring_header.dat` (write head and block sequence), under `.runtime_data/`. Worker-writable, read-only everywhere else — the client *and* both compute workers map it. `WriteHead` is the monotonic count of samples since the last `reset()`, not a physical index; `BlockSeq` bumps on every `reset()`, which is how consumers detect a block boundary and drop stale cursors.

**[[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]] / [[mabr.acq.State|mabr.acq.State-Class-Reference]]** — enums travelling as queue messages, never through shared memory:

```
Cmd:   Prep · Run · Pause · Resume · Stop · Kill · Release
State: Idle · Ready · Acquire · Paused · Completed · Error
```

`Resume` is ignored unless a block is paused, so it can never re-run a completed one.

## Lifecycle

```matlab
[pool,ok] = mabr.pool(1);  % size the pool FIRST (3 if compute workers will join)
eng = mabr.acq.Engine(cfg, testing, @(msg) disp(msg), 'acquisition');  % progress sink, role
eng.waitUntilReady();       % one-time handshake; a fresh pool takes tens of seconds
eng.prep(spec);             % arm a block (spec from Schedule.renderSpec)
eng.run();                  % stream
eng.pause(); eng.resume();
eng.stop();                 % end the current block
eng.releaseDevice();        % close the audio device, keep worker + pool warm
eng.kill();                 % tear down the worker
```

`Engine` reuses whatever pool exists (it never sizes one — that is `mabr.pool`'s job, because a pool cannot be resized once the acquisition loop is on it). Startup runs `pctRunOnAll addpath(...)` before anything is deserialized, so a **reused** pool that predates the MABR path still resolves the `+mabr` namespace. After the handshake the worker's process is raised to `high priority` by `Engine.set_priority`, which goes through .NET (`System.Diagnostics.Process.PriorityClass`) rather than the legacy `wmic` — a deprecated Feature-on-Demand that Windows 11 24H2 and later no longer install, and which had been failing silently.

Killing the worker frees its *slot*, not the pool: `delete`-ing an `Engine` sends `Kill` and waits for the future, leaving an idle worker process resident. `mabr.shutdownPool` (run by `App.delete` under the default preference) is what gives the pool back.

### Why `Cmd.Release` exists

The worker opens its device on the first `Prep` and holds it until `Kill` — that is what keeps block-to-block latency down. But an ASIO device has exactly one owner, so **"controller idle" does not mean "device free"**: without `Release`, the first calibration after any acquisition could not open the device, and the only remedy would be restarting MABR. `CalibrationAdapter` calls it once per adapter; the next `Prep` reopens the device.

### Roles

`Engine.Role` (`'acquisition'` / `'stimulus'` → `WorkerName`) names the worker in every startup message and log line. A stimulation-only worker records nothing, and a log calling it an acquisition worker would mislead in exactly the mode where the user most needs certainty. `AcqController.workerRole(stimOnly)` owns the mapping; `Engine.setRole` is called per run (one worker is reused across runs that may switch modes) and logs the change. The label changes nothing about how the worker runs.

## The Prep payload

`prep()` takes the struct [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]]`.renderSpec` produces:

| Field | Meaning |
| --- | --- |
| `Plan` | a `mabr.stim.PlayPlan`: the waveforms of the stimuli the run presents, the onset list, and the stimulus index and polarity at each onset. Its size is the run's bank, not its duration |
| `PlayMatrix` | `[N x 2] single`, accepted **in place of** `Plan` for hand-built blocks |
| `SampleRate` | Hz — the bank's rate, which must equal the Config's `DACSampleRate` |
| `PlayerChannels` / `RecorderChannels` | `[signal timing]` device channels (default `[1 2]`) |
| `Device` | optional ASIO device name |
| `StimulationOnly` | open an output-only `audioDeviceWriter` and record nothing |
| `ExpectedOnsets` / `StimulusIndex` / `Polarity` | per-onset reference, for the **client's** finalization and alignment check — the worker just streams |
| `TestingFrameDelay` | s/frame, Test Mode pacing (tests only) |
| `Meta` | the first stimulus's metadata |

`PlayPlan.range` performs the same summation, in the same presentation order, as a whole-matrix render did — overlapping presentations are still summed — so concatenating `range()` over any frame boundaries is **bit-identical** to `PlayPlan.matrix()` (`verify_play_plan` asserts exactly that, and that the worker streams from one). A private cursor makes a sequential walk O(1) per frame.

Two things `renderSpec` refuses rather than papers over: a bank at a rate other than the Config's (`mabr:stim:Schedule:sampleRate` — `renderSpec` sends the *bank's* rate to the device while the controller decimates by the *Config's*: two clocks, not a rounding error), and a run longer than the ring buffer (`mabr:stim:Schedule:tooLong`, checked before anything is built). The worker records into a true ring that keeps only its newest lap, and finalization reads the block whole, so a run must fit one lap: 2²⁶ samples is ≈ 5.8 min at 192 kHz, twice that at 96 kHz.

## Test Mode (loopback) 🧪

`mabr.acq.Engine(cfg, true)` runs the entire engine with **no hardware**, and it is what the GUI calls **[[Test Mode]]** (`mabr.AudioSettings.Testing`, on by default). No device is opened; `stream_block` copies each frame of the continuous stimulus **straight into the ring buffer** — the signal column *and* the timing column, so onset recovery runs over exactly the pulses the plan rendered. A ~1e-6 dither is added to the signal so a loopback run is not perfectly degenerate (with a bit-exact copy every sweep of a condition would be identical, its SD exactly zero and its correlation exactly one, making the error bands and the correlation criterion untestable).

That copy is the substance of the mode: because the samples at an onset are by construction the samples the plan put there, a Test Mode run tests the plan, the render, the timing channel, the ring buffer, onset recovery, and the pairing of the k-th sweep with the k-th presentation. `AcqController.alignmentCheck` states the verdict after **every** recorded run (see below). Every verification script uses the mode; `Schedule.TestingFrameDelay` paces loopback frames against a running deadline for tests that need wall-clock realism.

Because Test Mode is fixed at `parfeval` time, toggling it forces `App.ensureController` to rebuild the worker. `StimulationOnly`, by contrast, rides **per block in the render spec** — `prepare_device` rebuilds the device on every `Prep` anyway, so switching costs nothing. Test Mode wins over stimulation-only wherever both are set.

## Stimulation-only streaming 📢

Under `StimulationOnly`, `prepare_device` opens an output-only **`audioDeviceWriter`** instead of an `audioPlayerRecorder` with a discarded input — which is what lets the mode run on hardware with **no input channels at all**. `stream_block` skips the ring-buffer write while the device clock still paces the loop; both play columns still go out, since something downstream may be reading the timing pulse. The worker reports how many play-matrix samples actually streamed (a `'streamed'` message sent *before* the `Completed` state, surfaced as `Engine.LastStream` = `.samples`/`.reason`) so an early-stopped run can be logged honestly — see the `.stimlog` writer in [[Data Model and File Formats]].

## Sweep extraction

Lives in `+metrics`, and is called by `mabr.compute.Pipeline` — in whichever process is doing the DSP:

- `mabr.metrics.find_timing_onsets` — pure function over a timing vector: first sample to reach threshold on a rising edge (hard-coded 0.1; the rig diagnostic measures your margin against it), onsets closer than the shadow (2 ms) merged.
- `mabr.metrics.extract_sweeps` — reads the ring buffer with an **explicit cursor passed in and out** by the caller; detects onsets only in the freshly arrived slice, windows only newly completed sweeps (at a stride of `Config.decimationFactor`, so a live sweep is already at the ADC rate), and caches them. Deterministic and testable despite touching shared memory.

**The slice boundary between them is load-bearing.** `find_timing_onsets` reports an onset at sample 1 of a vector that starts above threshold — right for a vector read on its own, wrong at `extract_sweeps`' incremental boundaries, where it is the middle of a pulse already counted. The shadow cannot be relied on to remove that duplicate, because a timing pulse spans its whole presentation (5–8 ms), routinely longer than the 2 ms shadow. So `extract_sweeps` reads the single sample *before* the slice and drops the onset when it was already above threshold. Without that check a boundary landing more than the shadow into a pulse inflates the live sweep count and — because the k-th onset is paired with the k-th planned presentation — shifts every later sweep onto the wrong condition: measured at **56 sweeps for 48 presentations** in `verify_stimulus_alignment`, which is the regression test. It only ever affected the live path; finalization reads the whole block in one call, so saved `.abr` files were never wrong.

## The client side of a run

[[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] (see [[Architecture]] for the state machine):

- `start()` first runs **`verifyTimingLoop`** — a synthetic timing-only block (a few unit pulses, no signal, built with `PlayPlan.fromMatrix`) streamed through the real `prep`/`run` path; if no pulse returns on the timing input, the session refuses with `mabr:ui:AcqController:timingNotDetected`. A private `SelfTestActive` flag hides the synthetic block from the normal state handlers. The verdict is cached against `Device`/`PlayerChannels`/`RecorderChannels` (`VerifiedAudioConfig`) and re-checked only when they change. It runs in Test Mode too (the timing column is copied through, so the code path is identical) and is skipped only under stimulation-only, where there is no input to loop back to.
- The **`LiveTimer`** (~20 Hz) is poll-and-dispatch: it takes the run's statistics from the DSP worker (`Compute.live()`, doing nothing on a tick with nothing new) or from its own `Pipeline.step` when there is none — the same struct either way — then `LivePlot.updateStats`, the metrics the advance criterion judges, and the early-stop check. The controller itself does no signal processing. The **`AuxTimer`** (`AuxPeriod`, 0.5 s) serves the `liveSnapshot` cache and the `MetricsUpdated` event. Neither runs under stimulation-only.
- `on_block_completed` → finalization: with a DSP worker, `Finalize` is sent and the controller returns in `BlockComplete`; the `'finalized'` reply (or the timeout) runs `assemble_blocks`. Without one, `finalize_run` = `Pipeline.finalize` (read the ring, recover onsets, `resample` to the ADC rate, split by stimulus, divide by `AmplifierGain`, filter, judge artifacts) followed by `assemble_blocks` (pair onsets with `Schedule.runSequence`, build one `Block` + one `.abr` per stimulus present, adopt each filtered trace through `Recording.withProcessed`, fire `BlockReady` always and `BlockSaved` only with an `OutputPath`, append make-up runs if the artifact policy asks). Under stimulation-only it writes a `.stimlog` instead and skips all of it.
- **`alignmentCheck`** runs after every recorded run: `mabr.metrics.alignment_report` holds the recovered onsets against `ExpectedOnsets` (a constant `Offset` is a cable, `Jitter` is the fault, `Extra` counts pulses the plan never rendered, `Truncated` is an early stop rather than a defect). The tolerance is **0** samples in Test Mode and **50 µs** on a rig — deliberately `verify_timing_loopback`'s own `MaxJitter` line, so MABR and its rig diagnostic cannot disagree. In Test Mode it adds the sample-exact waveform comparison (`compare_waveforms`, tolerance 1e-3 against the ~1e-6 dither). The verdict is announced from `emit_blocks` so it lands on the status line after the `BlockReady`/`BlockSaved` messages; the `AlignmentChecked` event carries the report and `LastAlignment` keeps it.

## Failure modes worth knowing

| Symptom | Cause |
| --- | --- |
| `handshakeTimeout` | Pool could not start, or the worker cannot resolve `+mabr` |
| `workerFailed` at startup | Worker errored during launch; the message carries the original error |
| `notPrepared` | `Run` arrived before `Prep` |
| `sampleRate` from `StimulusSet` / `Schedule` | The bank's rate ≠ the Config's `DACSampleRate` — re-render the bank at the rig's rate |
| `tooLong` from `Schedule` | The run exceeds one lap of the ring buffer — cut repetitions, shorten the ISI, or use a blocked strategy |
| `readOnly` from `RingBuffer` | Something tried to write through a read-only view |
| `timingNotDetected` at Start | Pre-run self-test found no timing pulse — check the loop-back cable and channel map |
| Red alignment warning after a run | Onsets drifted from the plan; run `verify_stimulus_alignment('Testing',false)` on the rig |

Worker errors are logged in red via `mabr.log.vprintf(0,1,...)` and surface as `WorkerError` events.

## Performance notes

- The ring buffer is sized (2²⁶ samples) to hold one whole run; `renderSpec` refuses longer runs *before* building anything, so an over-ambitious plan reports the real problem.
- `RingBuffer`'s writer caches the header and performs one header write per frame, never reading it back; `ensure_file` recreates a backing file whose size does not match (a stale file from another buffer size, or one truncated by a crash).
- Filter design never happens inside a tick: `set.Filters`/`set.Artifacts`/`set.Window` call `configure_pipeline`, which redesigns the chain at the ADC rate and broadcasts `Cmd.Configure` to the compute workers.
- Both view timers use `BusyMode='drop'` — a slow draw skips a tick rather than queueing a backlog.

---

⬅️ [[Architecture]] · ➡️ Next: [[Compute Workers]]
