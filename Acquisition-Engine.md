# ⚙️ Acquisition Engine

> **Track:** 🛠️ Developer · `+mabr/+acq/` — the load-bearing subsystem.

Acquisition runs on a **one-process parallel-pool worker**, launched once per session with `parfeval` and kept warm along with its `audioPlayerRecorder`. Control and state flow over **parallel queues**; recorded samples flow through **one** memory-mapped ring buffer.

## Components

**`mabr.acq.Engine`** (client, GUI process) — starts and keeps the pool warm, launches the worker, owns the read-only ring-buffer view, and turns worker messages into MATLAB **events** via a `DataQueue` `afterEach` callback. No busy-waits anywhere; the only bounded wait is the one-time startup handshake (`waitUntilReady`).

| Event | Payload |
| --- | --- |
| `StateChanged` | `.State` (a `mabr.acq.State`) |
| `BlockCompleted` | the current block finished or was stopped |
| `WorkerError` | `.Identifier` / `.Message` |

**`mabr.acq.worker_loop`** (runs **on** the worker) — owns the `audioPlayerRecorder`, streams the pre-rendered play matrix frame by frame (`Config.frameLength` = 1024), writes recorded ch1/ch2 into the ring buffer, and polls a `PollableDataQueue` **every frame** for commands. That per-frame poll is the load-bearing property: a criterion evaluated in the GUI process can stop a block within one frame of firing.

**`mabr.acq.RingBuffer`** — thin wrapper over the memmap surface: `ring_signal.dat` + `ring_timing.dat` (each `maxInputBufferLength` samples) plus a small `ring_header.dat` write-head header, under `.runtime_data/`. Worker-writable, client-read-only.

**`mabr.acq.Cmd` / `mabr.acq.State`** — enums travelling as queue messages, never through shared memory:

```
Cmd:   Prep · Run · Pause · Stop · Release · Kill
State: (startup…) Idle · Prepped · Running · Paused · Completed · Error
```

## Lifecycle

```matlab
eng = mabr.acq.Engine(cfg, testing, @(msg) disp(msg));  % 3rd arg: progress sink
eng.waitUntilReady();       % one-time handshake; pool spin-up takes tens of seconds
eng.prep(spec);             % arm a block (spec from Schedule.renderSpec)
eng.run();                  % stream
eng.pause(); eng.resume();
eng.stop();                 % end the current block
eng.releaseDevice();        % close the audio device, keep worker + pool warm
eng.kill();                 % tear down the worker
```

Startup runs `pctRunOnAll addpath(...)` before anything is deserialized, so a **reused** pool that predates the MABR path still resolves the `+mabr` namespace.

### Why `Cmd.Release` exists

The worker opens its `audioPlayerRecorder` on the first `Prep` and holds it until `Kill` — that is what keeps block-to-block latency down. But an ASIO device has exactly one owner, so **"controller idle" does not mean "device free"**: without `Release`, the first calibration after any acquisition could not open the device, and the only remedy would be restarting MABR. `CalibrationAdapter` calls it once per adapter; the next `Prep` reopens the device.

### Roles

`Engine.Role` (`'acquisition'` / `'stimulus'` → `WorkerName`) names the worker in every startup message and log line. A stimulation-only worker records nothing, and a log calling it an acquisition worker would mislead in exactly the mode where the user most needs certainty. `AcqController.workerRole` owns the mapping; `Engine.setRole` is called per run (one worker is reused across runs that may switch modes) and logs the change.

## Testing / loopback mode 🧪

`mabr.acq.Engine(cfg, true)` runs the entire engine with **no hardware** — played frames are fed straight back as recorded frames (the timing column passes through unchanged, so even the timing self-test exercises its real code path). Every verification script uses it, and it is the GUI's default. `Schedule.TestingFrameDelay` paces loopback frames for tests that need wall-clock realism.

Because testing mode is fixed at `parfeval` time, toggling it forces `App.ensureController` to rebuild the worker. `StimulationOnly`, by contrast, rides **per block in the render spec** — `prepare_device` rebuilds the device on every `Prep` anyway, so switching costs nothing.

## Stimulation-only streaming 📢

Under `StimulationOnly`, `prepare_device` opens an output-only **`audioDeviceWriter`** instead of an `audioPlayerRecorder` with a discarded input — which is what lets the mode run on hardware with **no input channels at all**. `stream_block` skips the ring-buffer write while the device clock still paces the loop; both play columns still go out. The worker reports how many play-matrix samples actually streamed (a `'streamed'` message sent *before* the `Completed` state, surfaced as `Engine.LastStream`) so an early-stopped run can be logged honestly — see the `.stimlog` writer in [[Data Model and File Formats]].

## Sweep extraction

Lives in `+metrics`, not the engine:

- `mabr.metrics.find_timing_onsets` — pure function over a timing vector (hard-coded 0.1 detection threshold; the rig diagnostic measures your margin against it).
- `mabr.metrics.extract_sweeps` — reads the ring buffer with an **explicit cursor passed in and out** by the caller; deterministic and testable despite touching shared memory.

## The client side of a run

`AcqController` (see [[Architecture]] for the state machine):

- `start()` first runs **`verifyTimingLoop`** — a synthetic timing-only block (a few unit pulses, no signal) streamed through the real `prep`/`run` path; if no pulse returns on the timing input, the session refuses with `mabr:ui:AcqController:timingNotDetected`. A private `SelfTestActive` flag hides the synthetic block from the normal state handlers. The verdict is cached against `Device`/`PlayerChannels`/`RecorderChannels` and re-checked only when they change. Skipped only under stimulation-only (no input exists to loop back).
- The ~20 Hz live timer extracts new sweeps, filters them (`filter_sweeps` runs the chain over the contiguous `[pre post]` segment — doubling the length `filtfilt` sees and keeping the edge transient in the baseline), previews the artifact policy, updates the live plot, and evaluates the advance criterion.
- `on_block_completed` → `finalize_run`: pair recorded onsets with `Schedule.runSequence`, de-interleave, judge artifacts on the filtered sweeps (`mabr.metrics.detect_artifacts`), build one `Block` + one `.abr` per stimulus present, fire `BlockReady` (always) and `BlockSaved` (only with an `OutputPath`), append make-up runs if the artifact policy asks.

## Performance notes

- The ring buffer is sized (2²⁶ samples ≈ 5.8 min @ 192 kHz) to hold one whole run; `renderSpec` refuses longer runs *before* allocating (`mabr:stim:Schedule:tooLong`).
- `AcqController.set.Filters` redesigns the cached live-rate filter on assignment because `designfilt` costs milliseconds and the tick runs 20×/s.
- The live timer uses `BusyMode='drop'` — a slow draw skips a tick rather than queueing a backlog.

---

⬅️ [[Architecture]] · ➡️ Next: [[Stimulus Pipeline]]
