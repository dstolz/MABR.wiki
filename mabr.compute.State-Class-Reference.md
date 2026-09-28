# `mabr.compute.State` Class Reference

Member-by-member reference for the enumeration a compute worker reports its state in:
[+mabr/+compute/State.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/State.m).

For the protocol in prose, read [[Compute Workers]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Enumeration members](#enumeration-members)
- [Transitions](#transitions)
- [Where it ends up](#where-it-ends-up)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class State {
        <<enumeration>>
        Idle = 0
        Ready = 1
        Working = 2
        Finalizing = 3
        Error = 4
    }

    compute_loop ..> State : sends
    ComputeEngine ..> State : DSP.State / Metrics.State

    note for State "int8-backed enumeration"
```

## Inheritance

```matlab
classdef State < int8
```

The same shape as [[mabr.acq.State|mabr.acq.State-Class-Reference]], carried over the
worker → client `DataQueue` as `struct('type','state','state',State.X)`.

## Enumeration members

| Member | Value | Meaning |
|---|---|---|
| `Idle` | 0 | Alive, nothing configured or no run in progress. Sent at start-up and again as the loop exits |
| `Ready` | 1 | Configured; waiting for a `RunStart` |
| `Working` | 2 | Stepping the pipeline over a run in progress |
| `Finalizing` | 3 | Running the finalization DSP (dsp role) |
| `Error` | 4 | The worker hit an error; details follow on the error channel |

## Transitions

As `mabr.compute.compute_loop` sends them:

```mermaid
stateDiagram-v2
    [*] --> Idle : loop starts
    Idle --> Ready : Configure (no run)
    Idle --> Working : Configure during a run
    Ready --> Working : RunStart
    Idle --> Working : RunStart (before any Configure)
    Working --> Ready : RunEnd
    Ready --> Finalizing : Finalize (dsp)
    Working --> Finalizing : Finalize (dsp)
    Finalizing --> Ready : reply sent
    Working --> Working : Configure (re-sent)
    Ready --> Ready : Configure (re-sent)
    Ready --> Idle : Kill
    Working --> Idle : Kill
```

`Error` is not sent as a state message by the worker. `ComputeEngine` sets a worker
record's `State` to `Error` itself when an `'error'` message arrives (a loop that threw
reports its identifier and message, then `Idle` as it exits).

> 💡 Nothing in MABR drives program flow off this state. Whether a worker can be used is
> `ComputeEngine.hasDSP()` / `hasMetrics()` — handshake received and not written off by
> the watchdog — and whether it is alive is judged from its publishes, not from what it
> last said it was doing.

## Where it ends up

`mabr.compute.ComputeEngine` stores the last state each worker reported on its worker
record: `ce.DSP.State` and `ce.Metrics.State` (both start `Idle`). No event is raised for a
state change.

## Usage

```matlab
ce = ctrl.Compute;                                   % an AcqController's ComputeEngine
if ce.hasDSP() && ce.DSP.State == mabr.compute.State.Finalizing
    disp('the DSP worker is finalizing the last run');
end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.compute.Cmd|mabr.compute.Cmd-Class-Reference]] — the command half of the protocol
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — the sender
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — where it is kept
- [[mabr.acq.State|mabr.acq.State-Class-Reference]] — the acquisition worker's equivalent
- [[Compute Workers]] — the subsystem in prose
