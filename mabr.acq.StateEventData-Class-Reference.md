# `mabr.acq.StateEventData` Class Reference

Member-by-member reference for the payload `mabr.acq.Engine`'s `StateChanged` and
`WorkerError` events carry:
[+mabr/+acq/StateEventData.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bacq/StateEventData.m).

For the events themselves, read [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]]; for
the protocol behind them, [[Acquisition Engine]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Methods](#methods)
- [Which event fills which field](#which-event-fills-which-field)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Defaults are shown as `= value`.

```mermaid
classDiagram
    class EventData {
        <<abstract>>
    }
    class StateEventData {
        <<handle>>
        +State = Idle
        +Identifier
        +Message
        +StateEventData(state, identifier, message)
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

    EventData <|-- StateEventData
    StateEventData --> State : carries
    Engine ..> StateEventData : notify StateChanged / WorkerError

    note for StateEventData "classdef (ConstructOnLoad)"
```

## Inheritance

```matlab
classdef (ConstructOnLoad) StateEventData < event.EventData
```

A plain `event.EventData` subclass, marked `ConstructOnLoad` as MATLAB's own examples of
custom event data are. Nothing in MABR saves an Engine or its events, so the attribute
changes nothing in practice.

## Properties

All public.

| Property | Type | Default | Meaning |
|---|---|---|---|
| `State` | `(1,1) mabr.acq.State` | `Idle` | The new acquisition state |
| `Identifier` | `(1,:) char` | empty | `MException`-style identifier, for errors |
| `Message` | `(1,:) char` | empty | Human-readable detail, for errors |

## Methods

| Method | What it does |
|---|---|
| `StateEventData(state,identifier,message)` | All three optional, in that order. An empty argument leaves its property at the default |

## Which event fills which field

| Engine event | `State` | `Identifier` / `Message` |
|---|---|---|
| `StateChanged` | the state the worker reported | empty |
| `WorkerError` | `State.Error` | the worker's identifier and message |
| `BlockCompleted` | — | notified with no payload of this type |

So one listener can serve both channels: check `Identifier` for emptiness rather than
subscribing twice.

## Usage

```matlab
lh = [ ...
    event.listener(eng,'StateChanged', @(~,e) onState(e)); ...
    event.listener(eng,'WorkerError',  @(~,e) onError(e))];

function onState(e)
    fprintf('worker -> %s\n', string(e.State));
end

function onError(e)
    warning(e.Identifier, '%s', e.Message);
end
```

Constructing one directly is only ever needed if you are driving the pattern yourself,
say in a test:

```matlab
d = mabr.acq.StateEventData(mabr.acq.State.Error, ...
        'mabr:acq:worker:notPrepared', 'Received Run before Prep.');
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.acq.State|mabr.acq.State-Class-Reference]] — the enumeration it carries
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — the only notifier
- [[mabr.ui.ProgStateEventData|mabr.ui.ProgStateEventData-Class-Reference]] — the same pattern one layer up
