# `mabr.compute.MessageEventData` Class Reference

Member-by-member reference for the payload every `mabr.compute.ComputeEngine` event
carries:
[+mabr/+compute/MessageEventData.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/MessageEventData.m).

Read [[Compute Workers]] for the events in context.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Properties](#properties)
- [Which event fills which field](#which-event-fills-which-field)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class EventData {
        <<abstract>>
    }
    class MessageEventData {
        +Role = ''
        +Type = ''
        +Data = []
        +MessageEventData(role, type, data)
    }

    EventData <|-- MessageEventData
    ComputeEngine ..> MessageEventData : notify Finalized / WorkerError / RosterChanged

    note for MessageEventData "classdef (ConstructOnLoad)"
```

## Inheritance

```matlab
classdef (ConstructOnLoad) MessageEventData < event.EventData
```

`ConstructOnLoad` is the documented contract for an `event.EventData` subclass, as it is
for [[mabr.acq.StateEventData|mabr.acq.StateEventData-Class-Reference]].

## Properties

| Property | Type | Default | Meaning |
|---|---|---|---|
| `Role` | `(1,:) char` | `''` | Which worker: `'dsp'` or `'metrics'` |
| `Type` | `(1,:) char` | `''` | What happened: the worker message type that caused the event |
| `Data` | any | `[]` | Whatever came with it |

The constructor takes them in that order, all optional.

Where `mabr.acq.StateEventData` has one typed field per piece of information, this class
has one untyped `Data`: the three events carry three different shapes, and the `Type` says
which.

## Which event fills which field

| `ComputeEngine` event | `Role` | `Type` | `Data` |
|---|---|---|---|
| `Finalized` | `'dsp'` | `'finalized'` | The worker's reply struct: `.runId`, `.result` (`mabr.compute.Pipeline.finalize`'s output, `[]` on failure), `.error` (`''` on success) |
| `WorkerError` | `'dsp'` or `'metrics'` | `'error'` | The error message struct: `.identifier`, `.message` |
| `RosterChanged` | `'metrics'` | `'roster'` | `ComputeEngine.Roster`: `.Id`, `.Keys`, `.Params` |

## Usage

The pattern `mabr.ui.AcqController` follows:

```matlab
lf = addlistener(ce,'Finalized', @(~,e) onFinalized(e));
le = addlistener(ce,'WorkerError',@(~,e) fprintf('%s worker: %s\n', e.Role, e.Data.message));

function onFinalized(e)
    reply = e.Data;
    if ~isempty(reply.error)
        warning('finalization of run %d failed: %s', reply.runId, reply.error);
        return
    end
    F = reply.result;          % F.Parts, F.OnsetsRaw, ...
end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the only notifier
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — the `finalize` result a `Finalized` event carries
- [[mabr.acq.StateEventData|mabr.acq.StateEventData-Class-Reference]] — the acquisition engine's payload
- [[Compute Workers]] — the subsystem in prose
