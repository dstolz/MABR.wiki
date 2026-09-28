# `mabr.acq.State` Class Reference

Member-by-member reference for the worker → client state enumeration:
[+mabr/+acq/State.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bacq/State.m).

For the protocol in prose, read [[Acquisition Engine]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Enumeration members](#enumeration-members)
- [State machine](#state-machine)
- [`Error` is the client's word, not the worker's](#error-is-the-clients-word-not-the-workers)
- [Not the same thing as `ProgState`](#not-the-same-thing-as-progstate)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

The values are the `int8` each member is stored as.

```mermaid
classDiagram
    class State {
        <<enumeration>>
        Idle = 0
        Ready = 1
        Acquire = 2
        Paused = 3
        Completed = 4
        Error = 5
    }

    class StateEventData {
        +State = Idle
        +Identifier
        +Message
    }

    worker_loop ..> State : reports
    Engine ..> State : State property
    StateEventData --> State : carries
    Engine ..> StateEventData : StateChanged / WorkerError
    AcqController ..> State : on_engine_state

    note for State "int8-backed enumeration"
```

## Inheritance

```matlab
classdef State < int8
```

Same reason as [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]]: an `int8` member travels
cleanly in a plain message struct over a `parallel.pool.DataQueue`.

## Enumeration members

| Member | Value | Meaning |
|---|---|---|
| `Idle` | 0 | Worker alive, no block prepared (also the last thing a worker says as its loop exits) |
| `Ready` | 1 | A block is prepared and armed, waiting for `Run` |
| `Acquire` | 2 | Actively streaming the current block (recording too, unless the block is stimulation only) |
| `Paused` | 3 | Streaming suspended in place — the device stays open |
| `Completed` | 4 | Current block finished (end of the plan, or `Stop`) |
| `Error` | 5 | The worker reported an error; details are on the `WorkerError` event |

## State machine

What [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] reports, command by
command:

```mermaid
stateDiagram-v2
    [*] --> Idle : loop started (after the handshake)
    Idle --> Ready : Cmd.Prep / Cmd.Stop
    Ready --> Ready : Cmd.Prep / Cmd.Stop
    Completed --> Ready : Cmd.Prep / Cmd.Stop
    Ready --> Acquire : Cmd.Run
    Completed --> Acquire : Cmd.Run (same block again)
    Acquire --> Paused : Cmd.Pause
    Paused --> Acquire : Cmd.Resume
    Acquire --> Completed : plan exhausted / Cmd.Stop
    Paused --> Completed : Cmd.Stop
    Ready --> Idle : Cmd.Release
    Completed --> Idle : Cmd.Release
    Acquire --> Exiting : Cmd.Kill (no Completed)
    Paused --> Exiting : Cmd.Kill
    Idle --> Exiting : Cmd.Kill
    Exiting --> [*] : final Idle
```

`Exiting` is not a member — it stands for the loop tearing down: it releases the device
and reports `Idle` one last time. A `Kill` mid-block still sends the `'streamed'` report,
but **no `Completed`**, so `Engine.BlockCompleted` does not fire for a killed block.

State **propagates as events, not polled shared memory** — replacing the legacy
`abr.stateAcq` values that lived in the `mabr_com.dat` memmap. The Engine turns each
report into a `StateChanged` notification carrying a
[[mabr.acq.StateEventData|mabr.acq.StateEventData-Class-Reference]], and raises
`BlockCompleted` on the transition *into* `Completed`.

> 🔑 **The `'streamed'` report arrives before `Completed`.** By the time a
> `BlockCompleted` listener runs, `Engine.LastStream` already says how many play-plan
> samples actually went out and why the block ended.

## `Error` is the client's word, not the worker's

The worker never sends `State.Error` as a state. It sends an `'error'` message, and the
Engine sets its own `State` to `Error` and raises `WorkerError`. What follows depends on
the error:

| Error | What the worker does next |
|---|---|
| `mabr:acq:worker:notPrepared` (a `Run` with nothing prepared) | Carries on waiting for commands. `Engine.State` stays `Error` until the next report |
| Anything thrown inside the loop — a device that will not open, a bad spec, a fault mid-stream | The loop **exits**: it releases the device and reports a final `Idle`, which lands on `Engine.State` after the `Error`. The worker is gone; a new `Engine` is needed |

So `Engine.State == Idle` after a `WorkerError` does not mean the worker recovered.
`mabr.ui.AcqController` handles this by moving to `ProgState.Error` on `WorkerError`
and never on the state report alone.

## Not the same thing as `ProgState`

Two state machines exist and they answer different questions:

| | [[mabr.acq.State\|mabr.acq.State-Class-Reference]] | [[mabr.ui.ProgState\|mabr.ui.ProgState-Class-Reference]] |
|---|---|---|
| Whose | the **worker's** | the **controller's** |
| Scope | one block | the whole schedule |
| Knows about | the audio device and the block being streamed | runs, finalization, advancing, completion |
| Set by | `worker_loop` (and `Engine`, for `Error`) | `AcqController.set_state` |

`AcqController` translates the first into the second in three handlers:
`on_engine_state` (`Acquire` → `ProgState.Acquire`, and the live timer starts unless the
run is stimulation only), `on_block_completed` (the `BlockCompleted` event →
`BlockComplete`, then `AdvanceBlock`, then either `PrepBlock` for the next run or
`SchedComplete`), and `on_engine_error` (`WorkerError` → `ProgState.Error`).

## Usage

```matlab
lh = event.listener(eng,'StateChanged', @(~,e) fprintf('%s\n', string(e.State)));

if eng.State == mabr.acq.State.Acquire
    eng.stop();
end

disp(enumeration('mabr.acq.State'))
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]] — the command half of the protocol
- [[mabr.acq.StateEventData|mabr.acq.StateEventData-Class-Reference]] — the event payload
- [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] — what reports these
- [[mabr.ui.ProgState|mabr.ui.ProgState-Class-Reference]] — the other state machine
- [[Acquisition Engine]] — the subsystem in prose
