# `mabr.ui.ProgState` Class Reference

Member-by-member reference for the controller's program-flow state:
[+mabr/+ui/ProgState.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/ProgState.m).

Read [[Acquisition Engine]] first for how the controller drives a schedule.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Enumeration members](#enumeration-members)
- [Static methods](#static-methods)
- [The flow](#the-flow)
- [Terminal states](#terminal-states)
- [Not the same thing as `acq.State`](#not-the-same-thing-as-acqstate)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member.

```mermaid
classDiagram
    class ProgState {
        <<enumeration>>
        Idle = 0
        PrepBlock = 1
        Acquire = 2
        BlockComplete = 3
        AdvanceBlock = 4
        SchedComplete = 5
        Error = -1
        +appearance(state)$
        +isTerminal(state)$
    }

    class ProgStateEventData {
        +State
        +Info
    }

    AcqController ..> ProgState : State, set_state
    ProgStateEventData --> ProgState : carries
    App ..> ProgState : lamp colour, enables
    ProgressMonitor ..> ProgState : the same lamp

    note for ProgState "int8-backed enumeration"
```

## Inheritance

```matlab
classdef ProgState < int8
```

A single explicit state object that replaces the legacy `abr.stateProgram` global-driven
`StateMachine`. Transitions are driven by engine events and user actions — **event-driven,
not polled from shared memory**.

## Enumeration members

| Member | Value | Meaning |
|---|---|---|
| `Idle` | 0 | Nothing running; waiting for the user to start |
| `PrepBlock` | 1 | Rendering and arming the current block on the worker |
| `Acquire` | 2 | Streaming/recording the current block |
| `BlockComplete` | 3 | Current block finished; finalize and save. With a DSP worker the controller **rests here** while the worker finalizes asynchronously, until its reply (or the finalize timeout) moves the plan on |
| `AdvanceBlock` | 4 | Choosing the next block in the schedule |
| `SchedComplete` | 5 | The whole schedule finished |
| `Error` | **−1** | An error occurred |

> 💡 **`Error` is −1, not 6.** It is not a later stage of anything — it is off the path
> entirely, and the negative value says so at a glance.

## Static methods

| Method | Returns |
|---|---|
| `[rgb,txt] = appearance(state)` | The lamp colour and caption for a state, in **one** place — the main window's Run panel and `mabr.ui.ProgressMonitor` show the same lamp, and two copies of the mapping would eventually disagree about what "Acquiring" looks like |
| `tf = isTerminal(state)` | `true` for `Idle`, `SchedComplete` and `Error` — the states a schedule **rests in** rather than passes through |

| State | Lamp | Caption |
|---|---|---|
| `Idle` | grey | `Idle` |
| `PrepBlock` | amber | `Preparing block…` |
| `Acquire` | green | `Acquiring` |
| `BlockComplete` | blue | `Block complete` |
| `AdvanceBlock` | amber | `Advancing…` |
| `SchedComplete` | blue | `Schedule complete` |
| `Error` | red | `Error` |

## The flow

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PrepBlock : start()
    PrepBlock --> Acquire : worker reports acq.State.Acquire
    Acquire --> BlockComplete : block completed (end of run, stopBlock or abort)
    BlockComplete --> AdvanceBlock : after_finalize
    BlockComplete --> Idle : after_finalize with HaltAfterBlock (abort)
    AdvanceBlock --> PrepBlock : Schedule.advance() returned a run
    AdvanceBlock --> SchedComplete : advance() returned []
    SchedComplete --> PrepBlock : start() / repeatLastBlock()
    Idle --> PrepBlock : repeatLastBlock()
    Error --> PrepBlock : start()
    Acquire --> Error : WorkerError
```

`stopBlock()` and `abort()` both end the current block early through `Engine.stop()`, so
both arrive at `BlockComplete` the ordinary way; the difference is what happens once the
run's results are in — `stopBlock` advances, `abort` sets `HaltAfterBlock` and rests in
`Idle`. `after_finalize` is the one tail every path shares: finalized in-process, by the
DSP worker's reply, after the finalize timeout, or (stimulation only) after the `.stimlog`
is written. An engine error can arrive from any state; the diagram shows the common one.

## Terminal states

`ProgState.isTerminal` treats `Idle`, `SchedComplete`, and `Error` as the states a
schedule **rests in** rather than passes through. `mabr.ui.App.isRunning` is the
complement: a controller exists and has not settled into one of them.

That distinction drives the whole enable model — `configControls` lock while running and
unlock at rest; `liveControls` stay live throughout — and it is also what takes down the
Run panel's PREVIEW / STIMULATION ONLY / TEST MODE banner, and what the progress monitor
watches to know a schedule has ended.

`App.m` keeps two file-local helpers, `isTerminal` and `stateAppearance`, that simply
forward to these statics.

## Not the same thing as `acq.State`

Two state machines, two questions:

| | [[mabr.acq.State\|mabr.acq.State-Class-Reference]] | `mabr.ui.ProgState` |
|---|---|---|
| Whose | the **worker's** | the **controller's** |
| Scope | one block | the whole schedule |
| Knows about | the audio device and the play matrix | runs, finalization, advancing, completion |
| Set by | `worker_loop` | `AcqController.set_state` (which also fires `StateChanged`) |

`AcqController.on_engine_state` is the one place the first is translated into the second.

## Usage

```matlab
lh = event.listener(controller,'StateChanged', @(~,e) ...
        fprintf('%s\n', string(e.State)));

[rgb, txt] = mabr.ui.ProgState.appearance(controller.State);

if controller.State == mabr.ui.ProgState.Acquire
    controller.stopBlock();
end

if mabr.ui.ProgState.isTerminal(controller.State)
    disp('schedule at rest')
end

disp(enumeration('mabr.ui.ProgState'))
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.ProgStateEventData|mabr.ui.ProgStateEventData-Class-Reference]] — the payload
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — the owner
- [[mabr.acq.State|mabr.acq.State-Class-Reference]] — the other state machine
- [[mabr.ui.ProgressMonitor|mabr.ui.ProgressMonitor-Class-Reference]] — the other window showing the lamp
- [[Running an Experiment]] — the lamp, and what each state looks like
