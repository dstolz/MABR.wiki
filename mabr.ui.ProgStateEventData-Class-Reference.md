# `mabr.ui.ProgStateEventData` Class Reference

Member-by-member reference for the payload `mabr.ui.AcqController`'s events carry:
[+mabr/+ui/ProgStateEventData.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/ProgStateEventData.m).

Read [[Acquisition Engine]] first for the controller's event model.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [What `Info` holds, per event](#what-info-holds-per-event)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class EventData {
        <<abstract>>
    }
    class ProgStateEventData {
        +State
        +Info
        +ProgStateEventData(state, info)
    }
    class ProgState {
        <<enumeration>>
        Idle
        PrepBlock
        Acquire
        BlockComplete
        AdvanceBlock
        SchedComplete
        Error
    }

    EventData <|-- ProgStateEventData
    ProgStateEventData --> ProgState : carries
    AcqController ..> ProgStateEventData : payload of all but ScheduleComplete
    App ..> ProgStateEventData : listeners

    note for ProgStateEventData "classdef (ConstructOnLoad)"
```

## Inheritance

```matlab
classdef (ConstructOnLoad) ProgStateEventData < event.EventData
```

`ConstructOnLoad` is what MATLAB requires of an `event.EventData` subclass so a listener
can attach to an object later loaded from a MAT-file.

## Properties

| Property | Type | Default | Role |
|---|---|---|---|
| `State` | `mabr.ui.ProgState` | `Idle` | The program state at the moment of the event |
| `Info` | `(1,1) struct` | `struct()` | Free-form payload — see below |

The constructor `ProgStateEventData(state,info)` takes both optionally; an empty argument
leaves the default in place.

One class serves every controller event, which is why `Info` is a struct rather than a
fixed field list: the events differ in what they have to say, not in how they say it.

## What `Info` holds, per event

| `AcqController` event | `Info` fields |
|---|---|
| `StateChanged` | empty — `State` is the new state (fired by `set_state`) |
| `MetricsUpdated` | the live metrics (`CurMetrics`) — `numSweeps`, `numArtifacts`, `numClean`, `corr`. Fired from the **aux** timer (~2 Hz, `AuxPeriod`), not the 20 Hz live tick, and only once the run has counted a sweep |
| `BlockReady` | `.block` — the finalized `mabr.data.Block`, once per stimulus recovered, whether or not anything is saved |
| `BlockSaved` | `.file` — the full path written |
| `AlignmentChecked` | `.report` — the alignment report for the run just finalized (also kept as `AcqController.LastAlignment`) |

> ⚠️ **`ScheduleComplete` carries no `ProgStateEventData`.** It is raised with a bare
> `notify(obj,'ScheduleComplete')`, so its listener receives a plain `event.EventData`;
> read `controller.State` (which is `SchedComplete` by then) if you need it.

> 🔑 **`BlockSaved` means "a file was written" — the extension says which kind.** A
> recorded run emits one `.abr` per condition; a stimulation-only run emits one `.stimlog`
> per run. A listener that cares branches on the extension rather than on a separate
> event.

`AlignmentChecked` is deliberately raised **after** the run's `BlockReady`/`BlockSaved`
events, since those write the status line and would otherwise overwrite the verdict.

## Usage

```matlab
lh = [ ...
    event.listener(c,'StateChanged',    @(~,e) app.onState(e)); ...
    event.listener(c,'MetricsUpdated',  @(~,e) app.onMetrics(e)); ...
    event.listener(c,'BlockReady',      @(~,e) org.addBlock(e.Info.block)); ...
    event.listener(c,'BlockSaved',      @(~,e) fprintf('wrote %s\n', e.Info.file)); ...
    event.listener(c,'AlignmentChecked',@(~,e) disp(e.Info.report.Summary)); ...
    event.listener(c,'ScheduleComplete',@(~,~) disp('schedule complete'))];
```

Constructing one directly is only needed if you are driving the pattern yourself:

```matlab
d = mabr.ui.ProgStateEventData(mabr.ui.ProgState.BlockComplete, ...
        struct('block',blk));
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.ProgState|mabr.ui.ProgState-Class-Reference]] — the enumeration it carries
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — the only notifier
- [[mabr.acq.StateEventData|mabr.acq.StateEventData-Class-Reference]] — the same pattern one layer down
- [[Test Mode]] — what the alignment report says
