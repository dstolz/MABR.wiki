# `mabr.stim.Schedule` Class Reference

Member-by-member reference for the object that decides *how* a bank is presented:
[+mabr/+stim/Schedule.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/Schedule.m).

For the strategies in prose, read [[Stimulus Pipeline]]. For writing a strategy of your
own, read [[Extending MABR]] and the
[[mabr.stim.strategy|mabr.stim.strategy-Class-Reference]] package page.

## Table of contents

- [Class diagram](#class-diagram)
- [MABR owns presentation](#mabr-owns-presentation)
- [Constant properties](#constant-properties)
- [Properties](#properties)
- [Read-only properties](#read-only-properties)
- [Dependent properties](#dependent-properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Strategies](#strategies)
- [Custom strategies](#custom-strategies)
- [Fixed and randomized ISI](#fixed-and-randomized-isi)
- [Reproducibility](#reproducibility)
- [Alternating polarity](#alternating-polarity)
- [Make-up and repeat runs](#make-up-and-repeat-runs)
- [The render spec](#the-render-spec)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one. Defaults are shown where they are a decision.

```mermaid
classDiagram
    class Schedule {
        <<handle>>
        +Strategies$
        +ISIModes$
        +Set
        +Config
        +Repetitions = []
        +Strategy = 'blocked'
        +StrategyFcn = []
        +StrategyParams = struct()
        +ISI = 1/21.1
        +ISIMode = 'fixed'
        +ISIRange = [1 1]/21.1
        +Seed = []
        +SilencePad = 0.25
        +PlayerChannels = [1 2]
        +RecorderChannels = [1 2]
        +Device = ''
        +StimulationOnly = false
        +TestingFrameDelay = 0
        +MakeupLimit = 1
        +Runs
        +Polarities
        +IsMakeup
        +IsRepeat
        +CurrentRun
        +RunCounts
        +MakeupUsed
        +NumRuns
        +MeanISI
        +MinISI
        +Schedule(set, cfg)
        +build()
        +reset()
        +current()
        +isComplete()
        +advance()
        +isRandomISI()
        +isIntermixed()
        +strategyLabel()
        +runSequence(r)
        +runPolarity(r)
        +recordRun(r, counts)
        +appendMakeup(counts)
        +dropPendingMakeup()
        +repeatRun(stimIndex)
        +resumeAt(r)
        +renderSpec(r)
        +summary()
        +overlaps()
        +normalizedRepetitions()
        +stream()
        #onsetPeriods(nPres, Fs)
        #customRuns(rs)
        #blockRuns(order, reps, alt)
        #cycleSequence(reps, alt, shuffleWithin, rs)
        +strategyIntermixes(strategy)$
        +fcnName(fcn)$
        +polaritySeries(n, alternates)$
        +startingRepetitions(set)$
    }

    Schedule --> StimulusSet : Set
    Schedule --> Config
    Schedule ..> PlayPlan : renderSpec builds one
    Schedule ..> strategy : context / normalize, under 'custom'
    AcqController --> Schedule : owns and walks
    Session --> Schedule
    Schedule ..> Engine : renderSpec -> prep
```

The walk a controller performs:

```mermaid
flowchart LR
    B["build()"] --> C["current()"]
    C --> R["renderSpec(r)"]
    R --> P["Engine.prep / run"]
    P --> F["finalize_run"]
    F --> RC["recordRun(r, counts)"]
    RC --> AM{"artifacts and Repeat?"}
    AM -- yes --> AP["appendMakeup(counts)"]
    AM -- no --> A
    AP --> A["advance()"]
    A -->|"[] = plan complete"| DONE[SchedComplete]
    A --> C
```

## MABR owns presentation

The external stimulus package supplies single waveforms. This class owns all three
presentation decisions, driven from the GUI:

| Decision | Property |
|---|---|
| Spacing between successive onsets | `ISI` / `ISIRange` (+ `ISIMode`) |
| How many times each entry is presented | `Repetitions` |
| How entries are combined across the array | `Strategy` (+ `StrategyFcn` under `'custom'`) |

That is why `mabr.stim.fromStimgen` deliberately drops stimgen's `StimPlay.ISI`,
`StimPlayer.ISI`, `SelectionType`, and `StimOrder`.

### One clock, checked at construction

The constructor refuses a non-empty bank whose `SampleRate` differs from
`cfg.DACSampleRate` (`mabr:stim:Schedule:sampleRate`). `renderSpec` sends the *bank's*
rate to the device while `mabr.ui.AcqController` decimates by the *Config's*, so a
mismatch is not a rounding problem: it is two different clocks, and every latency the
session reports would be wrong by their ratio. This is what an operator meets after
changing the device rate under a bank that cannot be regenerated at the new one (see
`mabr.ui.App.retuneStimuli`). The bank label turns red, and the remedy is to reload the
bank or set the rate back.

## Constant properties

| Property | Value |
|---|---|
| `Strategies` | `{'blocked','shuffled-blocks','interleaved','shuffled-cycles','shuffled','custom'}` |
| `ISIModes` | `{'fixed','random'}` |

## Properties

| Property | Default | Meaning |
|---|---|---|
| `Set` | empty `StimulusSet` | The `mabr.stim.StimulusSet` |
| `Config` | `mabr.Config` | The `mabr.Config` |
| `Repetitions` | `startingRepetitions(Set)` at construction | Per stimulus entry. A scalar is expanded over the bank (see `normalizedRepetitions`) |
| `Strategy` | `'blocked'` | One of `Strategies` |
| `StrategyFcn` | `[]` | The user's ordering function, used when `Strategy` is `'custom'` |
| `StrategyParams` | `struct()` | Tuning knobs passed through into the custom strategy's context under their own field names |
| `ISI` | `1/21.1` s | Onset-to-onset, used under `'fixed'` |
| `ISIMode` | `'fixed'` | Which of `ISI` / `ISIRange` decides the spacing. Validated with `mustBeMember` |
| `ISIRange` | `[1 1]/21.1` s | `[min max]`, drawn uniformly per interval under `'random'`. Positive and finite |
| `Seed` | `[]` | `[]` = nondeterministic. Any value fixes order and timing |
| `SilencePad` | `0.25` s | Silence bracketing a run |
| `PlayerChannels` | `[1 2]` | `[DACsignal DACtiming]` |
| `RecorderChannels` | `[1 2]` | `[ADCsignal ADCtiming]` |
| `Device` | `''` | ASIO device name |
| `StimulationOnly` | `false` | Playback + timing pulse, nothing recorded. Rides per block in the render spec |
| `TestingFrameDelay` | `0` | s/frame. Loopback pacing, tests only |
| `MakeupLimit` | `1` | Ceiling on artifact make-up, as a multiple of scheduled repetitions. Non-negative |

`ISIMode` is a **separate switch** rather than inferred from a degenerate range, so
turning randomization off and on again cannot lose the range it was set to. The GUI's
Random checkbox *is* this property.

`set.ISIRange` requires ascending order and **never silently sorts**. `[50 20]` is a
mistake about which bound is which, and quietly swapping it would hide that
(`mabr:stim:Schedule:isiRange`).

`StimulationOnly` differs from Test Mode in where it lives. Test Mode is baked into the
worker at `parfeval` time; this flag rides per block because `worker_loop`'s
`prepare_device` rebuilds the device on every `Prep`. Both play columns are still emitted,
since the timing pulse is as much an output as the signal.

## Read-only properties

`SetAccess = private`.

| Property | Meaning |
|---|---|
| `Runs` | Cell array; each cell is a run's stimulus indices, in play order |
| `Polarities` | Cell array; each cell is +1/−1 per onset, same size |
| `IsMakeup` | Parallel to `Runs`: appended as artifact make-up? |
| `IsRepeat` | Parallel to `Runs`: user-requested repeat? |
| `CurrentRun` | `0` = not started, or complete |
| `RunCounts` | Presentations actually recorded, per stimulus |
| `MakeupUsed` | Make-up presentations appended, per stimulus |

## Dependent properties

| Property | Meaning |
|---|---|
| `NumRuns` | `numel(Runs)` |
| `MeanISI` | The interval a **duration estimate** should be built on: `mean(ISIRange)` under `'random'`, else `ISI` |
| `MinISI` | The **shortest interval that can occur**, the worst case: `ISIRange(1)` under `'random'`, else `ISI` |

> 🔑 **Two numbers, two questions.** `MinISI` is what `overlaps()`, `renderSpec`'s overlap
> warning, and the GUI's overlap warning judge against: one short draw is enough to
> collide. `MeanISI` is what `summary().duration` estimates from, which makes a randomized
> plan's duration an *expectation* rather than a promise. `mabr.ui.App.isiSeconds` returns
> both, so the two questions cannot be confused.

## Methods

| Method | What it does |
|---|---|
| `Schedule(set,cfg)` | Construct. Both optional (`cfg` defaults to `mabr.Config`, `set` to an empty bank). Refuses a rate mismatch, sets `Repetitions` from `startingRepetitions`, and calls `build()` |
| `build()` | (Re)build the run list from `Repetitions` + `Strategy`. Call after changing either; `reset()` alone does not rebuild. Under `'custom'` this is the one place `StrategyFcn` is called |
| `reset()` | Return to exactly the state `build()` left, dropping make-up **and** repeat runs and restarting the make-up budget |
| `current()` / `isComplete()` / `advance()` | Walk the plan; `advance()` returns `[]` when complete |
| `isRandomISI()` | `ISIMode` is `'random'` |
| `isIntermixed()` | Does a single run mix more than one stimulus? Under `'custom'` with a built plan, asks the plan (see [below](#custom-strategies)) |
| `strategyLabel()` | How the strategy is **named in a record**: `Strategy`, or `'custom: <function name>'` |
| `runSequence(r)` / `runPolarity(r)` | Stimulus index / polarity at each onset of run *r* (default `CurrentRun`), in order |
| `recordRun(r,counts)` | Add presentations actually acquired, indexed by stimulus, to `RunCounts` |
| `appendMakeup(counts)` | Append make-up run(s); returns how many presentations were actually appended per stimulus |
| `dropPendingMakeup()` | Discard make-up runs not yet started; returns how many runs were removed and refunds their budget |
| `repeatRun(stimIndex)` | Append one more full run of `stimIndex` at its scheduled repetition count; returns that count |
| `resumeAt(r)` | Point the plan at run *r* so `advance()` continues from there |
| `renderSpec(r)` | Describe run *r* for the engine, as a spec carrying a `mabr.stim.PlayPlan`. See [below](#the-render-spec) |
| `summary()` | Plan overview for the GUI |
| `overlaps()` | True when the longest stimulus does not fit inside `MinISI` |
| `normalizedRepetitions()` | `Repetitions` as the plan uses them: scalar expanded over the bank, short vector zero-filled, negatives clamped, rounded |
| `stream()` | A **fresh** `RandStream('twister')`, seeded from `Seed` or from `'shuffle'` when `Seed` is empty |

`summary()` returns `numStimuli`, `numRuns`, `repetitions`, `presentations`,
`intermixed`, `isiMode`, `isi` (the mean), and `duration` (s, summed over runs as
`(n−1)·MeanISI + maxDuration + 2·SilencePad`).

`normalizedRepetitions` and `stream` are public because both are half of what a custom
strategy is handed. `mabr.stim.strategy.context` reads the normalized counts (reading
`Repetitions` raw would give the un-normalized form) and, when called without a stream,
takes one from `stream()`.

## Static methods

| Method | What it does |
|---|---|
| `strategyIntermixes(strategy)` | Does this strategy **name** mix stimuli inside one run? `true` for `interleaved`, `shuffled-cycles`, `shuffled`, **and `custom`** |
| `fcnName(fcn)` | A function handle's name for a log line or saved record: the `@` stripped, `'anonymous'` for an anonymous function, `''` for a non-handle |
| `polaritySeries(n,alternates)` | +1/−1 for *n* successive presentations of one entry |
| `startingRepetitions(set)` | Per-entry `Repetitions` where the source supplied one, else **512** |

## Strategies

| Strategy | Runs | Intermixed | Behaviour |
|---|---|---|---|
| `blocked` | one per stimulus | ✗ | Each the full repetition train, entries in array order |
| `shuffled-blocks` | one per stimulus | ✗ | As blocked, with the run **order** shuffled |
| `interleaved` | **one** | ✓ | Cycles A B C A B C …; an entry drops out once it has hit its count |
| `shuffled-cycles` | **one** | ✓ | As interleaved, each cycle's order shuffled independently |
| `shuffled` | **one** | ✓ | The whole multiset of presentations shuffled uniformly |
| `custom` | as many as the function returns | the plan decides | Whatever `StrategyFcn` returns; see [below](#custom-strategies) |

Entries with zero repetitions are left out of every built-in plan rather than given an
empty run. A plan with nothing to present leaves `CurrentRun = 0`.

> 🔑 **The five built-ins are permutations of a fixed multiset**, never probabilistic
> sampling: each entry is presented exactly its repetition count in all five. That is why
> the names say "shuffled" rather than "random". A custom strategy is *expected* to hold
> the same invariant and is warned when it does not, but is not refused.

Two consequences of intermixing:

- **The run always plays to completion.** Stopping it early would truncate whichever
  stimuli happened to fall last, unbalancing the design. So an online advance criterion
  is unavailable and the GUI greys the control out.
- **The recording is de-interleaved at save time**, by the per-onset `StimulusIndex`, so
  each stimulus ID still lands in its own `.abr`.

## Custom strategies

`Strategy = 'custom'` hands the ordering to `StrategyFcn`, a function of the form
`runs = f(ctx)`. `build()` calls it **once**, through the private `customRuns`:

```mermaid
flowchart LR
    B["build()"] --> S["stream()"]
    S --> CR["customRuns(rs)"]
    CR --> A{"StrategyFcn is a<br/>function handle?"}
    A -- no --> E1["error<br/>noStrategyFcn"]
    A -- yes --> CTX["strategy.context(obj,<br/>StrategyParams, rs)"]
    CTX --> F["StrategyFcn(ctx)"]
    F -- throws --> E2["error<br/>strategyFcn, named"]
    F --> N["strategy.normalize(out, ctx)"]
    N --> RP["Runs / Polarities"]
```

Three decisions here are deliberate:

- **No function, no plan.** `'custom'` with no `StrategyFcn` is refused
  (`mabr:stim:Schedule:noStrategyFcn`) rather than falling back to a built-in. A session
  presented in an order nobody chose, while the GUI still says "custom", is worse than one
  that will not start.
- **A strategy that throws is re-thrown named** as `mabr:stim:Schedule:strategyFcn`. The
  plan does not exist, and the caller (the GUI's plan preview, or `onStart`) needs to say
  *which* function failed. The stack alone does not, once the handle came from a file the
  GUI resolved.
- **`isIntermixed` asks the plan, not the name.** Whether a user's plan mixes stimuli is a
  property of the runs it produced. The *method* therefore inspects `Runs` (any run with
  more than one distinct index), while the *static* `strategyIntermixes`, which is all a
  caller holding no plan has, answers `true` conservatively for `'custom'`. A custom
  strategy that emits one stimulus per run keeps the correlation early stop and the
  Repeat button. With no plan built yet, the method falls back to the static.

`strategyLabel()` is what a record says: `custom: my_ordering`, not bare `custom`, because
a file recording only that the order was "custom" cannot be reproduced from.
`mabr.ui.AcqController` writes it into a `.stimlog`'s `Presentation.Strategy`.

The strategy is never called during acquisition, so it may be as expensive as it likes,
and for the same reason it cannot react to data. Reacting to data is what an advance
criterion is for; see [[mabr.stim.advance|mabr.stim.advance-Class-Reference]].

## Fixed and randomized ISI

`ISIMode` picks which setting decides the spacing:

| Mode | Behaviour |
|---|---|
| `'fixed'` | Every interval is `ISI`. Onsets land on a strict grid |
| `'random'` | Each interval is drawn independently and uniformly from `ISIRange` |

Randomizing decorrelates the presentation rate from line noise and from any periodicity in
the response itself, which a strict grid can otherwise average up alongside the signal.

The draw happens in `renderSpec` (the private `onsetPeriods`), once per render, from a
`RandStream` of the schedule's own. `renderSpec` accumulates one interval per presentation
(`onsets = [1; 1 + cumsum(periods)]`) rather than multiplying a period, which is what lets
no two gaps be the same. Each interval is rounded to whole samples and at least one
sample; an ISI (or range minimum) shorter than one sample is refused
(`mabr:stim:Schedule:isi`).

**Nothing downstream knows or cares.** The timing channel still marks every onset, so
sweep extraction and every metric are indifferent to the spacing, and the realized
intervals survive in each file's `ADC.SweepOnsets`. Covered by
`tests/verify_isi_jitter.m`.

## Reproducibility

Nothing in this class touches the global `rng`. `stream()` returns a **fresh**
`RandStream('twister')` each call, seeded from `Seed`, or from `'shuffle'` when `Seed` is
empty.

- `build()` takes one stream and uses it for every shuffle in the plan. Under `'custom'`
  it passes that **same** stream into the context as `ctx.randStream`, rather than letting
  the context call `stream()` again and hand the strategy the identical draws.
- `onsetPeriods` takes its own fresh stream at each `renderSpec` call.

So a set `Seed` makes the whole plan reproducible, order **and** timing. Because every
call seeds a new stream the same way, a seeded schedule also re-renders any given run with
the same intervals, and every run's interval sequence starts from the same draws.

## Alternating polarity

An entry flagged `alternatePolarity` has its successive presentations multiplied by
`+1, −1, +1, …`.

```mermaid
flowchart LR
    N["Repetitions = 512"] --> S["polaritySeries(512, true)"]
    S --> P["+1 x 256"]
    S --> M["-1 x 256"]
    P --> R["one run, 512 presentations"]
    M --> R
```

**This splits the count; it never doubles it**: `ceil(n/2)` normal, `floor(n/2)`
inverted. Polarity is assigned per presentation and travels with it through shuffling, so
under a shuffled strategy the inverted presentations land in shuffled positions too. In
the cycled strategies, cycle *c* is the *c*-th presentation of every entry still due, so
an alternating entry's sign is simply the parity of its cycle. `renderSpec` reports the
sign used at each onset.

A custom strategy gets the same assignment unless it supplies its own:
`mabr.stim.strategy.normalize` counts each entry's presentations across the whole plan,
which reproduces all three built-in assignments exactly.

## Make-up and repeat runs

Two ways a run gets appended, deliberately tracked separately:

| | `appendMakeup(counts)` | `repeatRun(stimIndex)` |
|---|---|---|
| Triggered by | `ArtifactPolicy.Repeat`, at finalization | The user's Repeat button (`AcqController.repeatLastBlock`) |
| Bounded by | `MakeupLimit` | nothing |
| Flag | `IsMakeup` | `IsRepeat` |
| Withdrawn by `dropPendingMakeup` | ✅ | ❌ |
| Dropped by `reset()` | ✅ | ✅ |

Both are **appended to the end of the plan** rather than splicing into the run that lost
the sweeps. A run's presentation plan is fixed before the worker starts streaming it and
cannot grow mid-flight. Appending also keeps every condition's first pass ahead of any
second, so a session cut short still covers the whole design rather than over-sampling its
early conditions.

One make-up run holds **one stimulus**, even under an intermixed strategy. It exists to
recover a specific condition's losses, and one stimulus per run keeps that accounting
exact.

The make-up budget per stimulus is `floor(MakeupLimit × reps) − MakeupUsed`. A request
over budget is capped, and the cap is logged as a critical line ("Artifacts are outpacing
recovery — check the electrode"). `MakeupLimit = 1` means a condition can at most be
presented twice over: enough to recover a realistic artifact rate, while a permanently
noisy electrode (where every make-up sweep is rejected too, asking for yet more) still
terminates.

`dropPendingMakeup` is what `AcqController.set.Artifacts` calls when the user clears
`Repeat` mid-schedule. It removes every make-up run *after* the current one (the run in
progress is kept, and runs already played are untouched because their data exists) and
refunds the budget they consumed. With `CurrentRun == 0` nothing is pending and it does
nothing.

`repeatRun` is only sensible when a run holds a single stimulus;
`AcqController.canRepeat` gates the GUI button on `isIntermixed()`. It refuses an index
off the bank (`repeatRange`) or a stimulus with zero scheduled repetitions (`repeatZero`).
After it appends onto a plan that had already reached completion, `resumeAt` is what
restarts automatic advancement. Appending alone does not, since nothing calls `advance()`
again on its own once the plan was walked to its end.

## The render spec

`renderSpec(r)` does **not** build a play matrix. It describes the run (the waveforms of
the stimuli it presents, where, and with what sign) as a
[[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]], and the worker synthesizes each
frame from that as the device is ready for it. A run therefore costs the GUI process the
size of its bank, not its duration, and the `Prep` message the same, instead of a 512 MB
`[N × 2]` for a run filling the ring.

| Field | Meaning |
|---|---|
| `Plan` | `mabr.stim.PlayPlan` over the stimuli **present** in the run (in first-appearance order), with `total` samples |
| `SampleRate` | Hz, the bank's rate |
| `ExpectedOnsets` | Sample index of each presentation, **silence pad included** |
| `StimulusIndex` | Which **bank** stimulus fired at each onset |
| `Polarity` | The sign applied there |
| `PlayerChannels` / `RecorderChannels` | Passed through |
| `StimulationOnly` / `TestingFrameDelay` | Passed through |
| `Meta` | `Set.meta(seq(1))` |
| `Device` | Passed through, **only when non-empty** |

The run's length is `N = lastOnset + longestSignalInRun − 1`. With `P = round(SilencePad·Fs)`
samples in front and behind, it is rounded up to whole frames:
`total = ceil((N + 2P)/frameLength)·frameLength`. The onsets are shifted by `P`.

The plan's timing channel is one unit pulse over each presentation's span, or the entry's
own `Timing` where it has one. MABR synthesizes it because sweep extraction depends on it.

Two safety behaviours:

- **The buffer check runs before anything is built.** A run whose `total` exceeds
  `Config.maxInputBufferLength` raises `mabr:stim:Schedule:tooLong` with the numbers and
  the three ways to fix it (fewer repetitions, a shorter ISI, or a blocked strategy). The
  recording still has to fit the ring even though the plan no longer has to be
  materialized.
- **Overlapping presentations are summed, not clipped.** When the longest stimulus is
  longer than `MinISI`, the log says so as a critical line (naming "the shortest ISI in
  the range" under `'random'`), and the GUI warns up front through `overlaps()`.

## Error identifiers

| Identifier | Raised by | When |
|---|---|---|
| `mabr:stim:Schedule:sampleRate` | constructor | The bank's rate differs from `Config.DACSampleRate` |
| `mabr:stim:Schedule:isiRange` | `set.ISIRange` | `max < min` |
| `mabr:stim:Schedule:strategy` | `build` | `Strategy` is not one of `Strategies` |
| `mabr:stim:Schedule:noStrategyFcn` | `build` | `'custom'` with no `StrategyFcn` |
| `mabr:stim:Schedule:strategyFcn` | `build` | The custom strategy threw; the message names it |
| `mabr:stim:strategy:*` | `build`, via `strategy.normalize` | The custom strategy returned something that is not a plan |
| `mabr:stim:Schedule:runRange` | `runSequence`, `runPolarity`, `resumeAt` | Run index out of range |
| `mabr:stim:Schedule:repeatRange` | `repeatRun` | Stimulus index out of range |
| `mabr:stim:Schedule:repeatZero` | `repeatRun` | Stimulus has 0 scheduled repetitions |
| `mabr:stim:Schedule:isi` | `renderSpec` | The ISI (or range minimum) is shorter than one sample |
| `mabr:stim:Schedule:tooLong` | `renderSpec` | The run would not fit the ring buffer |

## Usage

```matlab
cfg = mabr.Config;
set = mabr.stim.demoStimuli(cfg);          % already a StimulusSet

sch = mabr.stim.Schedule(set, cfg);        % Repetitions from the bank (256 each here)
sch.Strategy    = 'shuffled-cycles';
sch.ISIMode     = 'random';
sch.ISIRange    = [40 60]/1000;
sch.Seed        = 7;                       % reproducible order AND timing
sch.build();

s = sch.summary();
fprintf('%d runs, %d presentations, ~%.1f min (%s)\n', ...
    s.numRuns, s.presentations, s.duration/60, sch.strategyLabel());

if sch.overlaps(), warning('stimulus is longer than the shortest ISI'); end

r = sch.current();
while ~isempty(r) && r > 0
    spec = sch.renderSpec(r);              % spec.Plan is a mabr.stim.PlayPlan
    % ... eng.prep(spec); eng.run(); ... then count what was recorded:
    counts = accumarray(sch.runSequence(r)', 1, [set.numStimuli 1])';
    sch.recordRun(r, counts);
    r = sch.advance();
end
```

A custom order, with a knob of its own:

```matlab
sch.Strategy       = 'custom';
sch.StrategyFcn    = @mabr.stim.strategy.custom_template;   % loudest first, per frequency
sch.StrategyParams = struct('note','threshold series');     % arrives as ctx.note
sch.build();
sch.isIntermixed()     % false: one stimulus per run, so early stop stays available
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Stimulus Pipeline]] — the strategies in prose, with pictures
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — what it schedules
- [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]] — what a render spec carries
- [[mabr.stim.strategy|mabr.stim.strategy-Class-Reference]] — the custom-strategy contract
- [[mabr.stim.advance|mabr.stim.advance-Class-Reference]] — early stop, for blocked runs
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]] — what triggers `appendMakeup`
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — what walks the plan
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — what consumes a render spec
- [[Extending MABR]] — writing a custom strategy, with worked examples
