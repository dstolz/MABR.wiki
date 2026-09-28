# `mabr.acq.Cmd` Class Reference

Member-by-member reference for the client → worker command enumeration:
[+mabr/+acq/Cmd.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bacq/Cmd.m).

For the protocol in prose, read [[Acquisition Engine]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Enumeration members](#enumeration-members)
- [Which commands are honoured when](#which-commands-are-honoured-when)
- [How a command travels](#how-a-command-travels)
- [Why `Release` exists](#why-release-exists)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

The values are the `int8` each member is stored as.

```mermaid
classDiagram
    class Cmd {
        <<enumeration>>
        Prep = 1
        Run = 2
        Pause = 3
        Stop = 4
        Kill = 5
        Resume = 6
        Release = 7
    }

    class State {
        <<enumeration>>
        Idle
        Ready
        Acquire
        Paused
        Completed
        Error
    }

    Engine ..> Cmd : sends
    worker_loop ..> Cmd : polls
    worker_loop ..> State : replies

    note for Cmd "int8-backed enumeration"
```

## Inheritance

```matlab
classdef Cmd < int8
```

Inheriting from `int8` makes the members comparable and castable, which is what lets them
ride in a plain message struct across a `parallel.pool.PollableDataQueue`.

## Enumeration members

| Member | Value | Meaning |
|---|---|---|
| `Prep` | 1 | Configure the worker for a new block. The payload is the render spec: the run's [[mabr.stim.PlayPlan\|mabr.stim.PlayPlan-Class-Reference]] (or, for a hand-built block, an explicit `[N × 2]` `PlayMatrix`) plus the block parameters. The worker rebuilds its audio device for the block and replies `Ready` |
| `Run` | 2 | Stream the prepared block **from the start** |
| `Pause` | 3 | Pause streaming in place, keeping the audio device open |
| `Stop` | 4 | End the current block early. The block still ends in `Completed` |
| `Kill` | 5 | End any block in progress, release the device, and terminate the worker loop |
| `Resume` | 6 | Continue a paused block |
| `Release` | 7 | Close the audio device but keep the worker — and the warm pool — alive. Also forgets the prepared block, so the next `Run` needs a `Prep` first |

> 💡 **`Resume` does nothing unless a block is paused.** That is deliberate: the command
> can never re-run an already-completed block, so a stray Resume is inert rather than
> destructive. `Run` is the command that streams a block, and it always starts from
> sample 1.

## Which commands are honoured when

[[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] reads the queue in three
places, and each one acts on a different subset. A command that arrives where it is not
listed is **taken off the queue and dropped**, not held for later.

| Where the worker is | Acts on | Dropped |
|---|---|---|
| Between blocks (`Idle` / `Ready` / `Completed`) | `Prep`, `Run`, `Stop` (replies `Ready`), `Release`, `Kill` | `Pause`, `Resume` |
| Streaming (`Acquire`) | `Stop`, `Kill`, `Pause` | `Prep`, `Run`, `Resume`, `Release` |
| Paused | `Resume`, `Stop`, `Kill` | `Prep`, `Run`, `Pause`, `Release` |

Two consequences worth knowing:

- **`Run` after `Completed` streams the same block again.** The worker keeps the last
  `Prep` payload until the next `Prep` or a `Release`.
- **`Release` sent mid-block is lost.** Stop the block first.
  `mabr.stim.CalibrationAdapter` refuses to calibrate while the acquisition worker is
  streaming, which is what keeps this from happening in practice.

`Run` before any `Prep` (or after a `Release`) is refused with the worker error
`mabr:acq:worker:notPrepared`.

## How a command travels

```mermaid
sequenceDiagram
    participant A as AcqController
    participant E as Engine
    participant Q as PollableDataQueue
    participant W as worker_loop

    A->>E: prep(spec)
    E->>Q: struct('cmd',Cmd.Prep,'data',spec)
    W->>Q: poll (0.1 s timeout while idle)
    Q-->>W: Prep + payload
    W-->>E: State.Ready (DataQueue)
    A->>E: run()
    E->>Q: struct('cmd',Cmd.Run,'data',[])
    W-->>E: State.Acquire
    Note over W: renders and streams frame by frame,<br/>polling the queue (timeout 0) each frame
    W-->>E: 'streamed' report
    W-->>E: State.Completed
```

Commands are **messages, not shared memory** — replacing the legacy `abr.Cmd` values that
were multiplexed through the `mabr_com.dat` memmap.

While a block streams, the queue is polled with a zero timeout **once per frame**. A frame
is `Config.frameLength = 1024` samples (about 5.3 ms at 192 kHz), so `Pause`/`Stop`/`Kill`
take effect within one frame. That responsiveness is also what makes an online advance
criterion possible: `mabr.stim.advance.corr_threshold` can stop a run the moment a
response is detected, which the legacy design documented it could not do.

## Why `Release` exists

From the first `Prep` on, the worker holds an audio device between blocks until `Kill`
(it is rebuilt at each `Prep`, but never handed back on its own). An ASIO device has
exactly one owner, so **"controller idle" does not mean "device free"**.

Without `Release`, anything else needing the device —
[[mabr.stim.CalibrationAdapter|mabr.stim.CalibrationAdapter-Class-Reference]] — would be
locked out for the rest of the session, and the only remedy would be restarting MABR. The
next `Prep` reopens the device from scratch.

## Usage

You normally send these through `mabr.acq.Engine`'s named methods rather than by hand:

```matlab
eng.prep(spec);        % Cmd.Prep
eng.run();             % Cmd.Run
eng.pause();           % Cmd.Pause
eng.resume();          % Cmd.Resume
eng.stop();            % Cmd.Stop
eng.releaseDevice();   % Cmd.Release
eng.kill();            % Cmd.Kill
```

The enumeration itself behaves like any MATLAB enum:

```matlab
c = mabr.acq.Cmd.Stop;
disp(int8(c))                 % 4
disp(c == mabr.acq.Cmd.Stop)  % 1
disp(enumeration('mabr.acq.Cmd'))
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.acq.State|mabr.acq.State-Class-Reference]] — the reply half of the protocol
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — the only sender
- [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] — the only receiver
- [[Acquisition Engine]] — the subsystem in prose
