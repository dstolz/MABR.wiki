# `mabr.acq.worker_loop` Function Reference

The acquisition loop that runs **on** the parallel pool worker — the half of the engine
that owns the audio device, renders each frame of the stimulus, and writes what comes
back into the ring buffer:
[+mabr/+acq/worker_loop.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bacq/worker_loop.m).

Read [[Acquisition Engine]] first; the client half is
[[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Signature](#signature)
- [One function, three device modes](#one-function-three-device-modes)
- [Startup](#startup)
- [Messages](#messages)
- [Commands](#commands)
- [Opening the device](#opening-the-device)
- [Streaming a block](#streaming-a-block)
- [Test Mode: the stimulus is the recording](#test-mode-the-stimulus-is-the-recording)
- [Release, Kill, and exit](#release-kill-and-exit)
- [Errors](#errors)
- [Process priority](#process-priority)
- [Internal helpers](#internal-helpers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`worker_loop` is a function, not a class; the diagram shows it with its local functions
(`#`, not callable from outside the file) and what it talks to.

```mermaid
classDiagram
    class worker_loop {
        <<function>>
        +worker_loop(rootPath, resultQueue, testing)
        #stream_block(cmdQueue, resultQueue, rb, apr, spec, cfg, testing)
        #wait_while_paused(cmdQueue)
        #prepare_device(apr, spec, testing)
        #getdef(s, f, d)
        #send_state(q, state)
        #send_error(q, id, msg)
    }

    class PlayPlan {
        +N
        +range(i0, i1)
        +fromSpec(spec)$
    }

    Engine ..> worker_loop : parfeval, once per session
    worker_loop --> RingBuffer : the one writer
    worker_loop ..> PlayPlan : fromSpec, then range() per frame
    worker_loop ..> Cmd : polls
    worker_loop ..> State : reports
    worker_loop --> audioPlayerRecorder : full duplex
    worker_loop --> audioDeviceWriter : stimulation only
```

## Signature

```matlab
mabr.acq.worker_loop(rootPath, resultQueue, testing)
```

| Argument | Type | Meaning |
|---|---|---|
| `rootPath` | `char` | The MABR repository root (`mabr.Config.root`). Added to the worker's path if it is a folder, so the `+mabr` namespace resolves |
| `resultQueue` | `parallel.pool.DataQueue` | Worker → client channel. The Engine's `afterEach` listens on it |
| `testing` | `logical` | **Test Mode**: open no device and copy the stimulus into the ring buffer. Fixed for the life of the loop |

No outputs. It returns only when told to (`Cmd.Kill`) or when something inside it throws.

It is launched once per session by the `Engine` constructor:

```matlab
parfeval(pool, @mabr.acq.worker_loop, 0, mabr.Config.root, resultQueue, testing)
```

> 💡 **The worker never sees the client's `Config`.** It builds its own `mabr.Config`
> from constants, which is enough: it needs only `frameLength` and the ring-buffer
> paths, and both are the same in every process. The sample rate is **per block**, in the
> spec's `SampleRate`, so a rate change on the client needs no new worker for this reason
> (the client rebuilds one anyway, for its own).

## One function, three device modes

Everything the worker does for a block depends on which of three modes it is in, decided
in this order:

```mermaid
flowchart TD
    P["Cmd.Prep arrives"] --> T{"testing?"}
    T -- yes --> TM["Test Mode<br/>no device at all"]
    T -- no --> S{"spec.StimulationOnly?"}
    S -- yes --> W["audioDeviceWriter<br/>output only, ASIO"]
    S -- no --> R["audioPlayerRecorder<br/>full duplex"]

    TM --> F1["each frame: plan frame + dither<br/>written straight into the ring"]
    W --> F2["each frame: played out<br/>nothing recorded"]
    R --> F3["each frame: played out,<br/>the returned frame written to the ring"]
```

| Mode | Device | What reaches the ring buffer | Paced by |
|---|---|---|---|
| Test Mode (`testing`) | none | the stimulus frame itself, both columns | `TestingFrameDelay`, if set; otherwise as fast as the CPU copies |
| Stimulation only (`spec.StimulationOnly`, not Test Mode) | `audioDeviceWriter` | nothing (the ring is reset and left empty) | the device clock |
| Normal | `audioPlayerRecorder` | the recorded frame: column 1 signal, column 2 timing | the device clock |

Test Mode wins everywhere: with `testing` true, `StimulationOnly` is ignored. Test Mode is
fixed at launch, but stimulation only rides in each block's spec, so one worker can switch
between recording and not recording from one block to the next.

## Startup

In order:

1. `addpath(rootPath)`.
2. `cfg = mabr.Config`.
3. Create the command queue, a `parallel.pool.PollableDataQueue`, and send the
   **handshake** carrying it and the worker's PID. Until this arrives the client has no
   way to talk to the worker.
4. Open the ring buffer **writable** (`mabr.acq.RingBuffer(cfg,true)`).
5. Report `State.Idle` and log that the loop started — saying so explicitly when it is in
   Test Mode, since no device will be opened.

Then it waits for commands, polling the queue with a 0.1 s timeout.

## Messages

### Client → worker

Every command is `struct('cmd', mabr.acq.Cmd, 'data', payload)`. Only `Prep` carries a
payload: the render spec, whose fields are tabulated in
[The block spec](mabr.acq.Engine-Class-Reference#the-block-spec) on the Engine page. In
short: `Plan` (a [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]]) or, for a
hand-built block, `PlayMatrix`; `SampleRate`; and optionally `PlayerChannels`,
`RecorderChannels`, `StimulationOnly`, `Device`, `TestingFrameDelay`.

### Worker → client

Every message is a struct with a `type`:

| `type` | Other fields | Sent |
|---|---|---|
| `'handshake'` | `cmdQueue`, `pid` | Once, at startup |
| `'state'` | `state` — a [[mabr.acq.State\|mabr.acq.State-Class-Reference]] | On every transition |
| `'streamed'` | `samples`, `reason` (`'completed'`, `'stopped'`, `'killed'`) | Once per `Run`, as the block ends — **before** `Completed` |
| `'error'` | `identifier`, `message` | On `Run` with nothing prepared, and on anything thrown inside the loop |

> 🔑 **`'streamed'` is sent before `State.Completed`.** The Engine stores it in
> `LastStream`, so a `BlockCompleted` listener already knows how many samples of the plan
> went out and why the block ended. In a stimulation-only run nothing comes back through
> the ring buffer, and this count is the only evidence of how far a stopped run got —
> `AcqController.log_stim_run` uses it to flag the presentations never reached.

## Commands

Between blocks the loop acts on these; the full table of what is honoured in which state
is on [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]].

| Command | What the loop does | Replies |
|---|---|---|
| `Prep` | Keep the payload as the prepared block and rebuild the device for it (`prepare_device`) | `Ready` |
| `Run` | Stream the prepared block from sample 1 (`stream_block`), then send `'streamed'` | `Acquire` … `Completed` (none after a Kill) |
| `Stop` | Nothing to stop | `Ready` |
| `Release` | Release the device, and forget the prepared block | `Idle` |
| `Kill` | Leave the loop | final `Idle` |
| `Pause`, `Resume` | Nothing: no block is running | — |

The prepared block survives a `Run`, so a second `Run` streams the same block again. Only a
new `Prep` or a `Release` replaces it.

## Opening the device

`prepare_device(apr, spec, testing)` runs on **every** `Prep`:

- **Test Mode** — returns no device at all, and does not read `SampleRate` or anything
  else from the spec.
- Otherwise it **releases the previous device** first (either class; `release` works on
  both), then builds a new one for this block. That is why the channel mapping, the device,
  the rate, and stimulation only can all change between blocks at no extra cost.

| | Full duplex | Stimulation only |
|---|---|---|
| Class | `audioPlayerRecorder` | `audioDeviceWriter` |
| Rate | `spec.SampleRate` | `spec.SampleRate` |
| Channels | `PlayerChannelMapping = PlayerChannels` (default `[1 2]`), `RecorderChannelMapping = RecorderChannels` (default `[1 2]`) | `ChannelMappingSource = 'Property'`, `ChannelMapping = PlayerChannels` |
| Driver | ASIO (the only one `audioPlayerRecorder` supports) | `Driver = 'ASIO'`, named explicitly |
| Bit depth | `'32-bit float'` | `'32-bit float'` |
| Device | `spec.Device` when present and non-empty | the same |

Each open is logged with its channel mapping.

> ⚠️ **Stimulation only opens a different class, not a recorder with its input ignored.**
> That is what lets the mode run on hardware with **no input channels at all**. The driver
> has to be named because `audioDeviceWriter` defaults to DirectSound on Windows, which
> would neither resolve a device name taken from the ASIO device list
> (`mabr.AudioSettings.availableDevices`) nor honour 192 kHz.

`mabr.AudioSettings.probeSampleRate` opens the same class the worker would, for the same
reason.

## Streaming a block

`stream_block` streams the prepared block frame by frame and returns why it ended and how
many samples went out:

```mermaid
flowchart TD
    A["src = PlayPlan.fromSpec(spec)<br/>rb.reset(); report Acquire"] --> B{"i ≤ N?"}
    B -- no --> Z["nStreamed = i-1<br/>return reason"]
    B -- yes --> C["poll(cmdQueue, 0)"]
    C -->|Stop / Kill| Z
    C -->|Pause| D["report Paused<br/>wait_while_paused"]
    D -->|Resume| E["report Acquire<br/>restart pacing clock"]
    D -->|Stop / Kill| Z
    C -->|nothing| F
    E --> F["frame = src.range(i, i+1023)"]
    F --> G["Test Mode: copy to ring<br/>stim only: play<br/>normal: play + record to ring"]
    G --> H["i = i + frame length<br/>(Test Mode: pace)"]
    H --> B
```

Points that are decisions:

- **Frames are synthesized on demand.** `mabr.stim.PlayPlan.fromSpec(spec)` gives a frame
  source — the spec's `Plan`, or `PlayPlan.fromMatrix` around an explicit `PlayMatrix` —
  and `src.range(i, hi)` returns that frame as `[n × 2] single` (signal, timing). No whole
  play matrix exists in either process. `range` performs the same summation, in the same
  presentation order, as a whole-matrix render, so overlapping presentations are summed
  exactly as before and the frames are bit-identical to `PlayPlan.matrix()`.
- **One frame is `Config.frameLength` = 1024 samples**; the last one is whatever remains.
- **The ring is reset at the start of every block** (`rb.reset()`: write head to 0,
  `BlockSeq` bumped), in every mode — stimulation only included, which keeps the write
  head honest for whatever runs next.
- **Commands are polled with a zero timeout every frame**, so `Pause`/`Stop`/`Kill` take
  effect within one frame.
- **A Stop is checked before the frame is played**, so the frame that was about to go out
  is not counted. `nStreamed` is exactly what reached the device.
- **Underruns and overruns** reported by the device are logged at level 0 with their
  count; they do not stop the block.
- **Pacing (Test Mode only).** With no device there is no sample clock, so the loop would
  run as fast as it can copy. With `TestingFrameDelay > 0` it paces against a running
  deadline (`paceFrames × TestingFrameDelay` since the pacing origin) rather than a
  `pause` per frame, which on Windows has millisecond granularity and would drift. Time
  spent paused is not owed back: resuming restarts the pacing clock.

The block's start and end are logged, with the mode (`block`, `stimulation-only block`, or
`Test Mode block (stimulus -> acquisition buffer)`), the sample and frame counts, how many
samples were streamed, and the final write head.

## Test Mode: the stimulus is the recording

With `testing` true, each frame of the plan is written straight into the ring buffer —
**both columns**. The timing column is copied too, so onset recovery runs over exactly the
pulses the plan rendered rather than a substitute for them.

That copy is the whole substance of the mode. Because the samples recorded at an onset are
by construction the samples the plan put there, a Test Mode run tests the correspondence
everything else rests on: plan, render, timing channel, ring buffer, sweep extraction, and
the pairing of the k-th sweep with the k-th presentation. `mabr.ui.AcqController`'s
alignment check states the verdict after each run.

> 💡 **Why there is a dither.** The signal column gets `randn/1e6` added — about 1e-6 of
> full scale, below any converter's noise floor and far under the tolerance the alignment
> check compares at. Without it every sweep of a condition would be identical: a standard
> deviation of exactly zero and a correlation of exactly one, which would leave the live
> view's error bands and the correlation advance criterion untestable in the one mode built
> for testing them. The timing column is copied exactly.

See [[Test Mode]] for what the mode is for and how it is marked in every file.

## Release, Kill, and exit

- **`Release`** (between blocks) releases the device, sets it to empty, and forgets the
  prepared block, so a later `Run` cannot stream against a device that is no longer open —
  it must `Prep` again, which reopens it. Reports `Idle`. This is what
  `Engine.releaseDevice` sends so that calibration can have the ASIO device.
- **`Kill`** ends the loop. During a block it ends the block first (`reason = 'killed'`):
  `'streamed'` is still sent, but `Completed` is not.
- **On exit**, however it happens, the loop releases the device if one is open, reports a
  final `Idle`, and logs that it is exiting.

## Errors

| Situation | What is sent | Does the loop continue? |
|---|---|---|
| `Run` with nothing prepared (never prepped, or after a `Release`) | `'error'`, `mabr:acq:worker:notPrepared`, "Received Run before Prep." | **Yes** |
| Anything thrown inside the loop — the ring buffer failing to open, a device that will not open at `Prep`, a spec with neither `Plan` nor `PlayMatrix` (`mabr:stim:PlayPlan:spec`), a device fault mid-stream | `'error'` with the exception's identifier and message; the exception is also logged with its stack | **No** — cleanup runs and the loop returns |

After the second kind the worker is gone: the Engine has raised `WorkerError`, and
`Engine.State` reads `Idle` once the final report lands. See
[`Error` is the client's word](mabr.acq.State-Class-Reference#error-is-the-clients-word-not-the-workers).

## Process priority

The worker does not set its own priority. It sends its PID in the handshake, and the
Engine raises it to **`'high priority'`** through `mabr.acq.Engine.set_priority`, which
uses .NET's `System.Diagnostics.Process` (no longer `wmic`). The compute workers run
below it — see [[Compute Workers]].

## Internal helpers

Local functions in the same file, **not callable from outside it**. Listed for reading
the source.

| Helper | Role |
|---|---|
| `stream_block(cmdQueue,resultQueue,rb,apr,spec,cfg,testing)` | Stream one prepared block; returns `[reason, nStreamed]` |
| `wait_while_paused(cmdQueue)` | Block while paused, polling every 0.05 s. Returns `''` on `Resume`, or `'stopped'`/`'killed'` |
| `prepare_device(apr,spec,testing)` | Release the old device and open the one this block needs; `[]` in Test Mode |
| `getdef(s,f,d)` | `s.(f)` when the field exists and is non-empty, else `d` |
| `send_state(q,state)` | Send `struct('type','state','state',state)` |
| `send_error(q,id,msg)` | Send `struct('type','error','identifier',id,'message',msg)` |

## Usage

Nothing calls `worker_loop` directly except `mabr.acq.Engine`, and it is not useful to:
it blocks until killed and expects its queue to be read by an `afterEach`. Drive it
through the Engine:

```matlab
cfg = mabr.Config;
eng = mabr.acq.Engine(cfg, true);      % launches worker_loop in Test Mode
eng.waitUntilReady();

sch = mabr.stim.Schedule(mabr.stim.demoStimuli(cfg), cfg);
sch.build();
eng.prep(sch.renderSpec(1));           % Cmd.Prep: the spec carries a PlayPlan
eng.run();                             % Cmd.Run: stream_block
% ... after BlockCompleted:
disp(eng.LastStream)                   % from the 'streamed' message

eng.releaseDevice();                   % Cmd.Release
delete(eng);                           % Cmd.Kill, then wait for the loop to exit
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Acquisition Engine]] — the subsystem in prose
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — the client half, and the block spec
- [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]], [[mabr.acq.State|mabr.acq.State-Class-Reference]] — the protocol
- [[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]] — what it writes
- [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]] — what it renders frames from
- [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — device, channels, rate, and the two modes
- [[Test Mode]] and [[Special Modes]] — Test Mode and stimulation only
- [[Verification Suite]] — `verify_engine_loopback`, `verify_play_plan`, `verify_test_mode`, `verify_stimulation_only`
