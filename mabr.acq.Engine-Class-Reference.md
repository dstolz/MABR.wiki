# `mabr.acq.Engine` Class Reference

Member-by-member reference for the client half of the acquisition engine:
[+mabr/+acq/Engine.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bacq/Engine.m).

This page is the class card. For how the two halves fit together, read
[[Acquisition Engine]] first; the other half is
[[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [What it replaced](#what-it-replaced)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Lifecycle](#lifecycle)
- [The block spec](#the-block-spec)
- [Roles: why the worker has a name](#roles-why-the-worker-has-a-name)
- [Process priority](#process-priority)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one. Defaults are shown as `= value`.

```mermaid
classDiagram
    class Engine {
        <<handle>>
        +Config
        +Testing = false
        +State = Idle
        +WorkerPID = -1
        +RingBuffer
        +Role = 'acquisition'
        +LastStream
        +WorkerName
        #Pool
        #Future
        #ResultQueue
        #CmdQueue
        #MsgListener
        #Progress
        +Engine(cfg, testing, progressFcn, role)
        +delete()
        +setRole(role)
        +waitUntilReady(timeout)
        +isReady()
        +prep(blockSpec)
        +run()
        +pause()
        +resume()
        +stop()
        +releaseDevice()
        +kill()
        +head()
        #report(fmt, varargin)
        #send_cmd(cmd, data)
        #on_worker_message(msg)
        #elevate_priority()
        +checkRole(role)$
        +capitalize(s)$
        +ensure_pool(progressFcn)$
        +set_priority(pid, level)$
    }

    class RingBuffer {
        +WriteHead
        +BlockSeq
        +NumValid
        +readBlock()
    }

    class PlayPlan {
        +N
        +range(i0, i1)
        +fromSpec(spec)$
    }

    Engine "1" o-- "1" RingBuffer : read-only view
    Engine ..> State : reports
    Engine ..> Cmd : sends
    Engine ..> StateEventData : event payload
    Engine ..> worker_loop : parfeval, once per session
    Engine ..> PlayPlan : carries in the Prep spec
    worker_loop ..> PlayPlan : range() per frame
    AcqController --> Engine : owns
    ComputeEngine ..> Engine : set_priority
```

The two processes, and the three channels between them:

```mermaid
flowchart LR
    subgraph CLIENT["GUI process"]
        E[Engine]
        RBc["RingBuffer<br/>read-only"]
    end
    subgraph WORKER["parpool worker"]
        W[worker_loop]
        P["PlayPlan.range<br/>one frame at a time"]
        RBw["RingBuffer<br/>writable"]
        DEV["audioPlayerRecorder<br/>or audioDeviceWriter<br/>(none in Test Mode)"]
    end

    E -->|"PollableDataQueue<br/>Cmd + spec (PlayPlan)"| W
    W -->|"DataQueue<br/>handshake, state,<br/>streamed, error"| E
    W --> P
    P --> DEV
    DEV --> RBw
    RBw -.->|"memmap<br/>ring_signal / ring_timing / ring_header"| RBc
```

What crosses the command queue is the run's **plan** — its waveforms, onsets, stimulus
indices and polarities — never a whole play matrix. The worker synthesizes each frame
from it as the device is ready for it.

## What it replaced

The Engine is the whole of the legacy `abr.Runtime` client machinery, gone:
`launch_bg_process` (`system('matlab.exe ...')`), the WMIC PID liveness checks,
`info.mat`, the `dac.wav` handoff, and the `mabr_com.dat` command/state memmap.

Most importantly it removes **every `while … pause(0.01)` busy-wait**. Worker messages
arrive on a `parallel.pool.DataQueue` and are dispatched by an `afterEach` callback, so
the Engine is event-driven throughout. The one bounded wait that remains is
`waitUntilReady`, and it is a one-time startup handshake, not a poll.

## Properties

### `SetAccess = private`

| Property | Default / Type | Meaning |
|---|---|---|
| `Config` | `mabr.Config` | The copy this engine was built with (`mabr.Config` when none is passed) |
| `Testing` | `false` | Test Mode; baked into the worker at `parfeval` time, so changing it means a new Engine |
| `State` | `mabr.acq.State.Idle` | Last state the worker reported, or `Error` after an error report |
| `WorkerPID` | `-1` | The worker process, from the handshake |
| `RingBuffer` | `mabr.acq.RingBuffer` | **Read-only** view of the shared buffer |
| `Role` | `'acquisition'` | `'acquisition'` or `'stimulus'` — see [below](#roles-why-the-worker-has-a-name) |
| `LastStream` | `struct('samples',0,'reason','')` | What the worker reported about the last block it streamed |

`LastStream` carries `.samples` (play-plan samples actually emitted) and `.reason`
(`'completed'`, `'stopped'` or `'killed'`), and is **cleared at each `prep`** so a stale
count cannot be mistaken for this block's. In stimulation-only mode nothing comes back
through the ring buffer, which makes this the only record of how far a run that was
stopped early actually got — `mabr.ui.AcqController.log_stim_run` reads it.

### `Dependent`

| Property | Value |
|---|---|
| `WorkerName` | `[Role ' worker']`: `'acquisition worker'` or `'stimulus worker'` |

### Private

`Pool`, `Future`, `ResultQueue` (worker → client `DataQueue`), `CmdQueue` (client →
worker `PollableDataQueue`, received in the handshake — empty until then), `MsgListener`,
and `Progress` — the startup status sink, `@(~) []` by default.

## Events

Listen to these to drive a UI.

| Event | Payload | Fires when |
|---|---|---|
| `StateChanged` | [[mabr.acq.StateEventData\|mabr.acq.StateEventData-Class-Reference]] (`.State`) | The worker reports a state |
| `BlockCompleted` | — | The worker reports `Completed` and the previous state was not `Completed`: the block finished or was stopped. Not raised for a killed block |
| `WorkerError` | `StateEventData` (`.State = Error`, `.Identifier`, `.Message`) | The worker reported an error |

> 🔑 **The `'streamed'` report arrives *before* the `Completed` state**, so a
> `BlockCompleted` listener already has `LastStream` filled in. That ordering is what
> lets a stimulation-only run write an honest `.stimlog` for a run cut short.

## Methods

| Method | What it does |
|---|---|
| `Engine(cfg,testing,progressFcn,role)` | Open the read-only ring buffer (creating its files on a fresh checkout), ensure a warm pool, add the repo root to every pool worker's path, wire the `afterEach` dispatcher, and launch `worker_loop` via `parfeval`. All arguments optional |
| `waitUntilReady(timeout)` | Bounded wait for the worker handshake (`timeout` default 120 s), reporting progress once a second. Returns `true`, or throws |
| `isReady()` | Has the handshake arrived? |
| `prep(blockSpec)` | Clear `LastStream` and send `Cmd.Prep` with the spec |
| `run()` / `pause()` / `resume()` / `stop()` | Send the corresponding [[mabr.acq.Cmd\|mabr.acq.Cmd-Class-Reference]] |
| `releaseDevice()` | Send `Cmd.Release`: close the audio device, keeping the worker and warm pool alive. A no-op before the handshake |
| `kill()` | Send `Cmd.Kill`. A no-op before the handshake |
| `setRole(role)` | Re-label a running worker. Logged when it changes |
| `head()` | `RingBuffer.WriteHead` — the monotonic sample count for this block |
| `delete()` | `kill`, then wait up to 5 s for the worker's future to finish before deleting the listener and cancelling whatever did not |

`progressFcn` (optional) is called with a `char` status message at each startup
milestone, so a UI can show what is happening while the pool spins up — which can take
tens of seconds on first use. A failing callback is logged, never thrown.

The commands sent by `prep`/`run`/`pause`/`resume`/`stop` require the handshake; before
it they throw `mabr:acq:Engine:notReady`.

> 💡 **Why `delete` waits.** The worker loop polls its queue every 0.1 s while idle, so it
> normally exits on its own well inside the 5 s. Waiting means the pool slot is free the
> instant `delete` returns — `mabr.pool` will only resize a pool with nothing running on
> it — and only a worker that did not exit gets cancelled.

### `releaseDevice` is not optional plumbing

From the first `prep` on, the worker holds an audio device between blocks until `kill`.
An ASIO device has exactly one owner, so **"controller idle" does not mean "device
free"**. Without this call, the first calibration after any acquisition could not open the
device, and the only remedy would be restarting MABR. The next `prep` reopens it.

`mabr.stim.CalibrationAdapter.borrowDevice` is the caller, once per adapter.

## Static methods

| Method | What it does |
|---|---|
| `checkRole(role)` | Lower-cases `role` and validates it against the only two the worker can be doing (`mabr:acq:Engine:badRole`). A typo would otherwise reach the log and a status line as though it meant something |
| `capitalize(s)` | Upper-case the first character; used for the "Acquisition worker ready" message |
| `ensure_pool(progressFcn)` | Reuse the current pool if it has at least one worker (whatever its size — `mabr.pool` may already have made it 3), otherwise start a 1-process pool (`parpool('Processes',1)`, falling back to `'local'` on older releases) |
| `set_priority(pid,level)` | Set a process's scheduling priority through .NET — see [Process priority](#process-priority) |

## Lifecycle

The Engine's view of one block. The full worker state machine, including what each command
does in each state, is on [[mabr.acq.State|mabr.acq.State-Class-Reference]].

```mermaid
stateDiagram-v2
    [*] --> Launching : Engine(cfg, testing)
    Launching --> Idle : handshake (waitUntilReady)
    Idle --> Ready : prep(spec)
    Ready --> Acquire : run()
    Acquire --> Paused : pause()
    Paused --> Acquire : resume()
    Acquire --> Completed : plan exhausted, or stop()
    Paused --> Completed : stop()
    Completed --> Ready : prep(next spec)
    Completed --> Idle : releaseDevice()
    Ready --> Idle : releaseDevice()
    Completed --> [*] : kill()
    Acquire --> Error : WorkerError
    Error --> [*] : loop exits
```

`Resume` is ignored unless a block is paused, so it can never re-run an already-completed
block. Because commands are polled **every frame** (1024 samples, about 5.3 ms at
192 kHz), `pause`/`stop`/`kill` take effect within one frame — which is also what makes an
online advance criterion possible at all.

## The block spec

Whatever `mabr.stim.Schedule.renderSpec(r)` returns — a plain struct. `worker_loop` reads
these fields, with a forgiving default for anything a caller may leave out:

| Field | Default | Meaning |
|---|---|---|
| `Plan` | — | A [[mabr.stim.PlayPlan\|mabr.stim.PlayPlan-Class-Reference]]: the waveforms of the stimuli the run presents, the onset list, and the stimulus index and polarity at each onset. What `renderSpec` always emits |
| `PlayMatrix` | — | `[N × 2]`, column 1 signal, column 2 timing. Accepted **instead of** `Plan` for hand-built blocks — `AcqController.verifyTimingLoop`'s self-test and the verification scripts |
| `SampleRate` | required (except in Test Mode) | Hz; the rate the device is opened at |
| `PlayerChannels` | `[1 2]` | Output channels: signal, timing |
| `RecorderChannels` | `[1 2]` | Input channels: signal, timing |
| `StimulationOnly` | `false` | Open an output-only `audioDeviceWriter` and record nothing. Ignored in Test Mode |
| `Device` | driver default | ASIO device name |
| `TestingFrameDelay` | `0` | Seconds per frame, Test Mode pacing. `AcqController` sets it to one frame's duration for every Test Mode run that does not set its own, so a loopback run takes real time |

`mabr.stim.PlayPlan.fromSpec(spec)` is the one place the choice between `Plan` and
`PlayMatrix` is made; a spec with neither is refused (`mabr:stim:PlayPlan:spec`).

`renderSpec` also puts `ExpectedOnsets`, `StimulusIndex`, `Polarity` and `Meta` on the
spec. The worker ignores those — they are for the controller, which de-interleaves the
recording with them and, in stimulation-only mode, writes the `.stimlog` from them.

> 💡 **Why a plan and not a matrix.** A run filling the ring buffer is a 512 MB
> `[N × 2] single` matrix. Rendering it in the GUI process and serializing it through the
> `Prep` message cost both processes that memory, for a signal that is really a handful of
> waveforms at a list of onsets. `PlayPlan.range(i0,i1)` performs the same summation, in
> the same presentation order, as the whole-matrix render did, so the frames the device
> receives are bit-identical — see `tests/verify_play_plan.m`.

## Roles: why the worker has a name

A worker that records nothing is not an acquisition worker, and a log saying otherwise is
misleading in exactly the mode where the user most needs to be sure. `Role` is therefore
carried in every startup message and log line the worker appears in, through
`WorkerName`.

It is **purely a label** — it changes no behaviour, and the mode itself rides per block in
the render spec (`StimulationOnly`). `mabr.ui.AcqController.workerRole(stimOnly)` is the
one place the mapping lives; the controller passes it to the constructor and
`AcqController.start` calls `setRole` for each run, since one worker is reused across
runs that may switch modes between them.

## Process priority

On the handshake the Engine raises the worker to **`'high priority'`**
(`elevate_priority` → `set_priority`). `mabr.compute.ComputeEngine` uses the same static
for its workers, below it.

`set_priority(pid,level)` accepts the legacy level names — `'normal'`, `'idle'`,
`'high priority'`, `'real time'`, `'below normal'`, `'above normal'`, case-insensitive —
and maps them onto `System.Diagnostics.ProcessPriorityClass`. It used to shell out to
`wmic`, which is a deprecated Feature-on-Demand that Windows 11 24H2 and later no longer
install by default, so the call had been failing quietly on new machines. .NET's `Process`
class is present in every Windows MATLAB, with no shell and nothing to parse.

- An unknown level throws `mabr:acq:Engine:badPriority`.
- Off Windows it returns without doing anything (after validating the level).
- A failure to apply is logged at level 0, in red, and not thrown: a worker at normal
  priority can still acquire.

## Errors

| Identifier | Raised by | When |
|---|---|---|
| `mabr:acq:Engine:workerFailed` | `waitUntilReady` | The worker's future finished with an error before the handshake |
| `mabr:acq:Engine:handshakeTimeout` | `waitUntilReady` | No handshake within `timeout` |
| `mabr:acq:Engine:notReady` | `prep`, `run`, `pause`, `resume`, `stop` | Called before the handshake |
| `mabr:acq:Engine:badRole` | constructor, `setRole`, `checkRole` | A role other than `'acquisition'` / `'stimulus'` |
| `mabr:acq:Engine:badPriority` | `set_priority` | An unknown priority level |

Errors *on the worker* do not throw here; they arrive as `WorkerError` events.

## Usage

```matlab
cfg = mabr.Config;
eng = mabr.acq.Engine(cfg, true, @(s) disp(s));   % Test Mode: no device opened

eng.waitUntilReady(60);

lh = event.listener(eng,'StateChanged', @(~,e) fprintf('%s\n', string(e.State)));
lc = event.listener(eng,'BlockCompleted', @(~,~) disp(eng.LastStream));

sch  = mabr.stim.Schedule(mabr.stim.demoStimuli(cfg), cfg);
sch.build();
spec = sch.renderSpec(1);                         % carries a mabr.stim.PlayPlan

eng.prep(spec);
eng.run();
% ... eng.head() advances; read samples through eng.RingBuffer ...

eng.kill();
delete(eng);
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Acquisition Engine]] — the subsystem in prose
- [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] — the other half
- [[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]] — where the samples travel
- [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]], [[mabr.acq.State|mabr.acq.State-Class-Reference]] — the protocol
- [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]] — what a `Prep` carries
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — what builds a block spec
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — the only thing that normally owns one
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the same shape, for the compute workers
- [[Special Modes]] and [[Test Mode]] — stimulation only, and what `testing = true` means
- [[Verification Suite]] — `verify_engine_loopback` drives all of this with no hardware
