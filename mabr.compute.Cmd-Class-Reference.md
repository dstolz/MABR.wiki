# `mabr.compute.Cmd` Class Reference

Member-by-member reference for the client → compute-worker command enumeration:
[+mabr/+compute/Cmd.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/Cmd.m).

For the protocol in prose, read [[Compute Workers]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Enumeration members](#enumeration-members)
- [Payloads](#payloads)
- [Messages, not shared memory](#messages-not-shared-memory)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class Cmd {
        <<enumeration>>
        Configure = 1
        RunStart = 2
        RunEnd = 3
        Finalize = 4
        AddCondition = 5
        ClearConditions = 6
        SetCustomMetric = 7
        Kill = 8
    }

    class State {
        <<enumeration>>
        Idle
        Ready
        Working
        Finalizing
        Error
    }

    ComputeEngine ..> Cmd : sends
    compute_loop ..> Cmd : polls
    compute_loop ..> State : replies

    note for Cmd "int8-backed enumeration"
```

## Inheritance

```matlab
classdef Cmd < int8
```

Shaped exactly like [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]]: an `int8`-backed enum
rides in a plain message struct across a `parallel.pool.PollableDataQueue`.

## Enumeration members

**One set for both worker roles**; each ignores what it does not handle.

| Member | Value | Role | Meaning |
|---|---|---|---|
| `Configure` | 1 | both | The DAC sample rate, the analysis window, the filter and artifact policies (as their `toStruct` forms) and the amplifier gain. Re-sent whenever any of them changes, so every process agrees about what a sweep is. A worker steps nothing before its first one |
| `RunStart` | 2 | both | A run is streaming: what its onsets belong to |
| `RunEnd` | 3 | both | The run ended: stop stepping, drop its live conditions |
| `Finalize` | 4 | dsp | Run the finalization DSP over the ring buffer and reply with a `'finalized'` message carrying the parts |
| `AddCondition` | 5 | metrics | A finalized condition for the session table |
| `ClearConditions` | 6 | metrics | Forget the session table (a new subject) |
| `SetCustomMetric` | 7 | metrics | A user-supplied metric function for one slot |
| `Kill` | 8 | both | Terminate the worker loop |

## Payloads

Every command travels as `struct('cmd',Cmd.X,'data',payload)`.

| Command | `data` |
|---|---|
| `Configure` | `DACSampleRate`, `Window` (s), `Filters` (struct), `Artifacts` (struct), `AmplifierGain` |
| `RunStart` | `RunId`, `StimIndex`, `Stimuli`, `Labels`, `Meta` (the bank's `meta` structs, indexed by stimulus) |
| `RunEnd` | `RunId` |
| `Finalize` | `RunId`, `StimIndex` |
| `AddCondition` | one [[mabr.compute.ConditionStore\|mabr.compute.ConditionStore-Class-Reference]] condition |
| `ClearConditions` | — |
| `SetCustomMetric` | `Slot`, `Fcn` |
| `Kill` | — |

## Messages, not shared memory

Control travels as messages, and only bulk data through shared memory. The one command
that exists purely because of that rule is `SetCustomMetric`: a function handle cannot live
in a memory map, so it arrives over the queue while everything else about a job rides in
[[mabr.compute.RequestBuffer|mabr.compute.RequestBuffer-Class-Reference]].

The worker drains every pending command before it runs a cycle, so a `Configure` sent just
before a tick is in force for that tick.

## Usage

You normally send these through [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]]'s
named methods rather than by hand:

| Method | Sends |
|---|---|
| `configure(...)` | `Configure` to both |
| `runStart(info)` / `runEnd(id)` | `RunStart` / `RunEnd` to both |
| `finalize(id,seq)` | `Finalize` to the DSP worker |
| `addCondition(c)` / `clearConditions()` | `AddCondition` / `ClearConditions` to the metrics worker |
| `setCustomMetric(slot,fcn)` | `SetCustomMetric` to the metrics worker |
| `kill()` | `Kill` to both |

```matlab
c = mabr.compute.Cmd.Finalize;
disp(int8(c))                        % 4
disp(enumeration('mabr.compute.Cmd'))
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.compute.State|mabr.compute.State-Class-Reference]] — the reply half of the protocol
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — the receiver
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the only sender
- [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]] — the acquisition worker's equivalent
- [[Compute Workers]] — the subsystem in prose
