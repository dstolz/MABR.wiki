# `mabr.stim.PlayPlan` Class Reference

Member-by-member reference for a run's play matrix, described rather than materialized:
[+mabr/+stim/PlayPlan.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/PlayPlan.m).

It is what `mabr.stim.Schedule.renderSpec` puts in a render spec and what
`mabr.acq.worker_loop` asks for one frame at a time. Read [[Stimulus Pipeline]] and
[[Acquisition Engine]] first for where it sits.

## Table of contents

- [Class diagram](#class-diagram)
- [Why a plan and not a matrix](#why-a-plan-and-not-a-matrix)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [What `range` computes](#what-range-computes)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class PlayPlan {
        <<handle>>
        +Signals
        +Timings
        +Onsets
        +StimIndex
        +Polarity
        +N = 0
        +MaxLen = 0
        +Matrix = []
        #KStart = 1
        #LastI0 = 0
        +PlayPlan(signals, timings, onsets, stimIndex, polarity, N)
        +range(i0, i1)
        +matrix()
        +fromMatrix(X)$
        +fromSpec(spec)$
    }

    Schedule ..> PlayPlan : renderSpec builds, spec.Plan
    Engine ..> PlayPlan : prep sends it to the worker
    worker_loop ..> PlayPlan : fromSpec, range per frame
    AcqController ..> PlayPlan : verifyTimingLoop sends a PlayMatrix, wrapped by fromMatrix
```

How a frame gets to the device:

```mermaid
flowchart LR
    SCH["Schedule.renderSpec(r)"] --> SPEC["spec.Plan"]
    HB["hand-built spec<br/>(timing self-test, tests)"] --> PM["spec.PlayMatrix"]
    SPEC --> FS["PlayPlan.fromSpec(spec)"]
    PM --> FS
    FS --> W["worker_loop.stream_block"]
    W -->|"each frame"| R["range(i, i + frameLength - 1)"]
    R --> DEV["audioPlayerRecorder<br/>or ring buffer (Test Mode)"]
```

## Why a plan and not a matrix

A run is a handful of waveforms placed at a list of onsets with a sign at each. A frame of
it is the sum of the (at most a few) presentations that overlap that frame. So the whole
`[N × 2]` play matrix never needs to exist.

It used to. For a run filling the ring buffer that matrix is **512 MB**, allocated in the
GUI process and then serialized through the `Prep` message to the worker. A `PlayPlan`
costs the size of the run's **bank**, not its duration, and so does the message that
carries it.

> 🔑 **Nothing about playback changed.** `range` performs the same summation, in the same
> presentation order, that a whole-matrix render did, so concatenating `range` over any
> frame boundaries is **bit-identical** to `matrix()`. `tests/verify_play_plan.m` holds
> the two against each other.

The ring-buffer ceiling on a *recording* still stands. `Schedule.renderSpec` refuses a run
longer than `Config.maxInputBufferLength` (`mabr:stim:Schedule:tooLong`) before it builds
a plan, because the worker records into a ring that keeps only its newest lap and
finalization reads it whole.

## Properties

### `SetAccess = private`

| Property | Default / Type | Meaning |
|---|---|---|
| `Signals` | `(1,:) cell` | One waveform (column) per stimulus **present in the run** |
| `Timings` | `(1,:) cell` | Explicit timing channel per stimulus, or `[]` where MABR synthesizes a unit pulse over the presentation |
| `Onsets` | `(:,1) double` | Absolute 1-based sample of each presentation, ascending, silence pad already included |
| `StimIndex` | `(:,1) double` | Index into `Signals`/`Timings` per onset. **Not** a bank index |
| `Polarity` | `(:,1) double` | +1/−1 applied at each onset |
| `N` | `0` | Total length of the run in samples, frame-padded |
| `MaxLen` | `0` | Longest waveform: the look-back a frame needs to find every presentation that can reach it |
| `Matrix` | `[]` | `[N × 2] single` when built by `fromMatrix`, else `[]` |

`StimIndex` indexes the plan's own small bank. `Schedule.renderSpec` builds that bank from
the run's distinct stimuli in first-appearance order and maps each onset onto it; the
**bank** index of each onset is the spec's separate `StimulusIndex` field.

### `Access = private`

| Property | Default | Meaning |
|---|---|---|
| `KStart` | `1` | First presentation that can still reach the next range: the cursor |
| `LastI0` | `0` | Where the last range started, for rewind detection |

## Methods

| Method | What it does |
|---|---|
| `PlayPlan(signals,timings,onsets,stimIndex,polarity,N)` | Construct and validate. With no arguments, an empty plan (what `fromMatrix` starts from) |
| `range(i0,i1)` | Samples `i0..i1` of the run (1-based, absolute) as `[i1-i0+1 × 2] single`: column 1 signal, column 2 timing |
| `matrix()` | The whole `[N × 2]`, for tests and small blocks. `zeros(0,2,'single')` when `N < 1` |

The constructor checks that `signals` and `timings` are cells of one length, that
`onsets`/`stimIndex`/`polarity` have one element per presentation, that onsets ascend and
start at 1 or later, that every `stimIndex` is an integer into `signals`, that each
waveform is a non-empty numeric vector, that each explicit timing channel is as long as its
signal, and that `N` reaches the end of the last presentation.

`range` accepts an empty request (`i1 = i0 − 1`) and returns `zeros(0,2,'single')`.

## Static methods

| Method | What it does |
|---|---|
| `fromMatrix(X)` | Wrap an explicit `[N × 2]` play matrix (column 1 signal, column 2 timing). `range` is then a plain slice of `Matrix` |
| `fromSpec(spec)` | The frame source for a render spec: `spec.Plan` when present and non-empty, else `fromMatrix(spec.PlayMatrix)` |

`fromSpec` is **the one place the worker decides** between the two. `fromMatrix` exists so
callers that hand-build a small block keep working unchanged: the timing loop-back
self-test (`mabr.ui.AcqController.verifyTimingLoop`, which still sends a `PlayMatrix`) and
the verification scripts.

## What `range` computes

For every presentation *k* whose span overlaps `[i0, i1]`, in presentation order:

| Column | Contribution |
|---|---|
| 1, signal | `+= Polarity(k) · w` over the overlap, so overlapping presentations are **summed** |
| 2, timing | set to `1` over the overlap when the stimulus has no explicit `Timing`; otherwise the element-wise `max` with that `Timing` |

That is exactly the arithmetic a whole-matrix render performed, which is why overlaps
behave as they always have (summed, and warned about up front by the GUI and by
`renderSpec`).

**The cursor makes a sequential walk O(1) per frame.** Each call skips presentations whose
onset is earlier than `i0 − MaxLen + 1` (they can no longer reach this frame), remembers
where it got to in `KStart`, and stops at the first onset past `i1`. A request for an
earlier range than the last one (a test, a re-read) resets the cursor by itself, so
random access is correct, just not constant-time.

## Error identifiers

| Identifier | Raised by | When |
|---|---|---|
| `mabr:stim:PlayPlan:bank` | constructor | `signals`/`timings` are not cells of one length |
| `mabr:stim:PlayPlan:presentations` | constructor | `onsets`, `stimIndex`, `polarity` differ in length |
| `mabr:stim:PlayPlan:order` | constructor | Onsets are not ascending |
| `mabr:stim:PlayPlan:index` | constructor | A `stimIndex` does not index into `signals` |
| `mabr:stim:PlayPlan:signal` | constructor | A stimulus has no waveform |
| `mabr:stim:PlayPlan:timing` | constructor | An explicit timing channel differs in length from its signal |
| `mabr:stim:PlayPlan:length` | constructor | `N` ends before the last presentation does |
| `mabr:stim:PlayPlan:onset` | constructor | The first onset is below 1 |
| `mabr:stim:PlayPlan:range` | `range` | The requested range falls outside `1..N` |
| `mabr:stim:PlayPlan:matrix` | `fromMatrix` | The matrix is not `[N × 2]` |
| `mabr:stim:PlayPlan:spec` | `fromSpec` | `spec.Plan` is not a `PlayPlan`, or the spec carries neither `Plan` nor `PlayMatrix` |

## Usage

From a schedule, which is how it is normally made:

```matlab
cfg  = mabr.Config;
sch  = mabr.stim.Schedule(mabr.stim.demoStimuli(cfg), cfg);
spec = sch.renderSpec(1);

plan = mabr.stim.PlayPlan.fromSpec(spec);      % what the worker does
fl   = cfg.frameLength;
for i = 1:fl:plan.N
    y = plan.range(i, min(i+fl-1, plan.N));    % [n x 2] single, one frame
    % ... hand y to the device ...
end
```

By hand, two overlapping presentations of one waveform, the second inverted:

```matlab
w    = single(hann(64));
plan = mabr.stim.PlayPlan({w}, {[]}, [11; 41], [1; 1], [1; -1], 128);
X    = plan.matrix();              % X(41:74,1) holds w(31:64) - w(1:34)
isequal([plan.range(1,60); plan.range(61,128)], X)   % true: frames concatenate exactly
```

Wrapping an explicit matrix, as the timing self-test does:

```matlab
tim  = zeros(4096,1);  tim(513:704) = 1;      % one timing pulse, no signal
plan = mabr.stim.PlayPlan.fromMatrix([zeros(4096,1) tim]);
y    = plan.range(1,1024);                       % a plain slice of plan.Matrix
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — `renderSpec`, which builds one
- [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] — the consumer, one frame at a time
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — `prep`, which carries it to the worker
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — where the waveforms and timing channels come from
- [[Stimulus Pipeline]] — from bank to device
- [[Verification Suite]] — `verify_play_plan`
