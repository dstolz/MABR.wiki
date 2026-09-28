# `mabr.stim.advance` Package Reference

Reference for the package that decides **when a run ends early**, the online advance
criteria:
[+mabr/+stim/+advance/](https://github.com/dstolz/MABR/tree/master/%2Bmabr/%2Bstim/%2Badvance).

Read [[Extending MABR]] first for writing one of your own; this page is the reference for
the five functions that define the contract and the two criteria MABR supplies.

## Table of contents

- [Package diagram](#package-diagram)
- [The contract in one line](#the-contract-in-one-line)
- [Why early stop is possible at all](#why-early-stop-is-possible-at-all)
- [Functions](#functions)
- [`context` — what a criterion is given](#context--what-a-criterion-is-given)
- [The supplied criteria](#the-supplied-criteria)
- [`validate`](#validate)
- [Blocked strategies only](#blocked-strategies-only)
- [How the controller drives it](#how-the-controller-drives-it)
- [Selecting one from the GUI](#selecting-one-from-the-gui)
- [Usage](#usage)
- [See also](#see-also)

## Package diagram

A package of plain functions, drawn as one `<<static only>>` box.

```mermaid
classDiagram
    class advance {
        <<static only>>
        +context(params, live)$
        +validate(fcn)$
        +num_sweeps(ctx)$
        +corr_threshold(ctx)$
        +custom_template(ctx)$
    }

    class AcqController {
        <<handle>>
        +AdvanceFcn = @mabr.stim.advance.num_sweeps
        +AdvanceParams
        #advance_met()
        #run_elapsed()
    }

    class AdvanceFcn {
        <<user function>>
        +done = f(ctx)
    }

    AcqController --> AdvanceFcn : called every live tick
    AcqController ..> advance : advance_met builds ctx with context
    AdvanceFcn <|.. advance : num_sweeps, corr_threshold, custom_template
    App ..> advance : validate at selection time
    AcqController ..> Schedule : skipped when isIntermixed()
    AcqController ..> Engine : stop() when done
```

## The contract in one line

```matlab
function done = my_criterion(ctx)   % ctx in, a single logical out
```

An advance criterion is a **pure predicate over a context struct**. Return `true` to end
the run early: the controller sends `Stop` and the worker halts within one frame. Return
`false` to keep going.

Two rules, stated in every file of the package:

1. **Always include a hard cap.** A criterion that never returns `true` simply runs until
   the scheduled repetitions (`ctx.targetSweeps`) are exhausted. No error, but no early
   stop either.
2. **Keep it cheap and side-effect-free.** It is called about 20 times a second on the GUI
   thread. A metric the controller does not compute belongs in `AcqController`'s live
   tick, built from a `mabr.metrics` function, not recomputed inside the predicate.

Unlike a custom presentation strategy (see
[[mabr.stim.strategy|mabr.stim.strategy-Class-Reference]]), which runs once per plan and
cannot see data, a criterion runs throughout acquisition and sees nothing *but* data. The
two compose.

## Why early stop is possible at all

The legacy design documented that it could not do this ("NOT CURRENTLY POSSIBLE TO UPDATE
THE NUMBER OF SWEEPS DURING PLAYBACK"), and its `abr_adv_corr_thr.m` was an empty stub.
The current acquisition worker polls its command queue **every frame** (1024 samples, about
5.3 ms at 192 kHz), so a `Stop` sent the moment a criterion fires takes effect within a
frame. `corr_threshold` is the real implementation of that stub, and `num_sweeps` is the
port of the legacy `abr_adv_num_sweeps.m`.

## Functions

| Function | Signature | What it does |
|---|---|---|
| `context` | `ctx = context(params, live)` | Merge tuning parameters and live metrics into the one struct every criterion is called with |
| `validate` | `[ok, msg] = validate(fcn)` | Check a function against the contract before it is trusted with a run |
| `num_sweeps` | `done = num_sweeps(ctx)` | Stop when `numSweeps >= targetSweeps` |
| `corr_threshold` | `done = corr_threshold(ctx)` | Stop when the running correlation reaches a threshold after a floor of sweeps, or at a hard cap |
| `custom_template` | `done = custom_template(ctx)` | The copy-me stereotype; its body is the same rule as `corr_threshold` |

## `context` — what a criterion is given

`context(params, live)` starts from `params` (`AcqController.AdvanceParams`; `struct()`
when empty) and copies every field of `live` over it. **Live metrics win over any
same-named parameter**: the metric is the current truth, the parameter only its threshold.

| Field | Kind | Meaning |
|---|---|---|
| `targetSweeps` | parameter | Sweeps the schedule will present for this run: the hard ceiling. The controller sets it to the run's presentation count at the start of every run |
| `corrThreshold` | parameter | Correlation an averaging criterion should reach. The GUI's threshold field |
| `minSweeps` | parameter | Clean sweeps required before a criterion may fire |
| `maxSweeps` | parameter | Optional hard cap below `targetSweeps` (`Inf` = none) |
| *anything else in `AdvanceParams`* | parameter | Passed through untouched, so a custom criterion carries its own knobs |
| `numSweeps` | live | **Clean** sweeps averaged so far, artifact-rejected ones excluded. The count to reason about, since it is what the average is built from |
| `numTotal` | live | All sweeps acquired so far, rejected ones included |
| `numArtifacts` | live | Sweeps rejected as artifact so far |
| `corr` | live | Running onset-contrast correlation, 0..1 (`mabr.metrics.partition_corr` over the clean sweeps) |
| `elapsedSeconds` | live | Wall-clock seconds since this run began streaming |

The controller's default `AdvanceParams` is
`struct('targetSweeps',512,'corrThreshold',0.5,'minSweeps',32,'maxSweeps',Inf)`.

## The supplied criteria

Both read every field through a local `getfield_default`, so a field left unset or empty
falls back to a default rather than erroring.

| Criterion | Rule | Defaults |
|---|---|---|
| `num_sweeps` | `numSweeps >= targetSweeps` | `targetSweeps = Inf`, `numSweeps = 0` |
| `corr_threshold` | `(numSweeps >= minSweeps && corr >= corrThreshold) \|\| numSweeps >= maxSweeps` | `corrThreshold = 0.5`, `minSweeps = 32`, `maxSweeps = Inf`, `corr = 0`, `numSweeps = 0` |
| `custom_template` | Same rule as `corr_threshold` | Same |

`num_sweeps` is the default `AdvanceFcn`, and in effect it means "play every repetition".
The controller sets `targetSweeps` to the run's own presentation count, and the run ends
by itself when its presentations run out, so the criterion cannot fire meaningfully
earlier. With artifacts rejected, the clean count falls short of `targetSweeps` and the run
simply plays out.

## `validate`

`[ok, msg] = validate(fcn)` returns `ok = true` when `fcn` is a function handle that,
called with a representative **mid-run** context, returns a single logical or numeric
scalar without erroring. Every documented field is populated, so a criterion touching any
of them is genuinely tested:

| Parameters | Live metrics |
|---|---|
| `targetSweeps = 512`, `corrThreshold = 0.5`, `minSweeps = 32`, `maxSweeps = Inf` | `numSweeps = 64`, `numTotal = 70`, `numArtifacts = 6`, `corr = 0.42`, `elapsedSeconds = 3.2` |

When `ok` is false, `msg` is a one-line reason for a dialog: `Not a function handle.`,
`Errored when called with a context struct: …`, or
`Must return a single logical (true = stop the run early).`

A criterion that relies on a knob of its own (a field only its `AdvanceParams` supplies)
will not find it in the validation context, so it should read that field defensively, the
way the supplied criteria do.

## Blocked strategies only

Criteria are evaluated **only when `Schedule.isIntermixed()` is false.** An intermixed run
pools sweeps from different conditions, so a correlation over it is meaningless, and
stopping it early would truncate whichever stimuli happened to fall last in the sequence,
unbalancing the design. The controller skips the criterion for those runs, the GUI greys
the Advance control out, and the runs always play to completion. A criterion never has to
reason about mixed sweeps.

A `custom` presentation strategy that emits one stimulus per run keeps early stop, because
`isIntermixed` asks the built plan rather than the strategy's name.

## How the controller drives it

```mermaid
sequenceDiagram
    participant T as live tick (~20 Hz)
    participant AC as AcqController
    participant C as advance.context
    participant F as AdvanceFcn
    participant E as Engine

    AC->>AC: run start: AdvanceParams.targetSweeps = numel(run)
    T->>AC: statistics (numSweeps, numClean, numArtifacts, R)
    AC->>AC: State == Acquire and not isIntermixed()?
    AC->>C: context(AdvanceParams, live)
    C-->>AC: ctx
    AC->>F: done = AdvanceFcn(ctx)
    F-->>AC: true
    AC->>E: stop()
    Note over E: worker halts within one frame, and the block finalizes on the sweeps it has
```

`advance_met` is the one place the live struct is built: `numSweeps` is the controller's
**clean** count, `numTotal` its total, `numArtifacts` its rejected count, `corr` the live
correlation, and `elapsedSeconds` comes from `run_elapsed` (0 before the first run of a
session). A stop is logged with the sweep count and the correlation it stopped at.

## Selecting one from the GUI

The Acquisition panel's **Advance** dropdown offers:

| Item | Criterion |
|---|---|
| `All Repetitions` | `num_sweeps` |
| `Correlation Threshold` | `corr_threshold`, with the threshold field beside it feeding `AdvanceParams.corrThreshold` |
| `Custom…` | Prompts for a function file, puts its folder on the path, and runs `validate` before accepting it. Once accepted it reads `Custom: <name>` |

A malformed criterion is refused at selection time, not 20 times a second mid-run. The
choice is remembered **by file** in a saved `.mabrcfg`, so it re-resolves next session.
When a restored strategy turns out to intermix stimuli, it wins over a saved
`Correlation Threshold`: early stop is meaningless for an intermixed run, configuration or
not.

## Usage

The supplied criteria, called directly:

```matlab
ctx = mabr.stim.advance.context( ...
    struct('targetSweeps',512,'corrThreshold',0.5,'minSweeps',64,'maxSweeps',Inf), ...
    struct('numSweeps',80,'corr',0.61));

mabr.stim.advance.num_sweeps(ctx)       % false: 80 < 512
mabr.stim.advance.corr_threshold(ctx)   % true: 80 >= 64 and 0.61 >= 0.5
```

A custom one, adding a wall-clock budget, handed to the controller:

```matlab
function done = corr_or_timeout(ctx)
    maxS = inf;
    if isfield(ctx,'maxSeconds'), maxS = ctx.maxSeconds; end   % our own knob
    hitCorr = ctx.numSweeps >= ctx.minSweeps && ctx.corr >= ctx.corrThreshold;
    done    = hitCorr || ctx.elapsedSeconds >= maxS || ctx.numSweeps >= ctx.maxSweeps;
end
```

```matlab
[ok, msg] = mabr.stim.advance.validate(@corr_or_timeout);   % ok = true

c.AdvanceFcn    = @corr_or_timeout;          % c is a mabr.ui.AcqController
c.AdvanceParams = struct('maxSeconds',120,'maxSweeps',2048, ...
                         'targetSweeps',2048,'corrThreshold',0.5,'minSweeps',64);
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Extending MABR]] — writing a criterion, with a worked example
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — `AdvanceFcn`, `AdvanceParams`, and the live tick that calls them
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — `isIntermixed`, which gates every criterion
- [[mabr.stim.strategy|mabr.stim.strategy-Class-Reference]] — the other extension point, which runs before any data exists
- [[mabr.metrics|mabr.metrics-Class-Reference]] — `partition_corr`, the source of `ctx.corr`
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — `stop()`, and why it lands within a frame
- [[Running an Experiment]] — the Advance control in use
- [[Verification Suite]] — `verify_online_advance` and `verify_custom_advance`
