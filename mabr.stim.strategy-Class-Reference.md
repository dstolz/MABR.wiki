# `mabr.stim.strategy` Package Reference

Reference for the package behind `Strategy = 'custom'`, which hands the presentation order
to a function of your own:
[+mabr/+stim/+strategy/](https://github.com/dstolz/MABR/tree/master/%2Bmabr/%2Bstim/%2Bstrategy).

Read [[Extending MABR]] first: it walks through writing one, with three worked examples.
This page is the reference for the five functions that define and enforce the contract.

## Table of contents

- [Package diagram](#package-diagram)
- [The contract in one line](#the-contract-in-one-line)
- [Functions](#functions)
- [`context` — what a strategy is given](#context--what-a-strategy-is-given)
- [`normalize` — what a strategy may return](#normalize--what-a-strategy-may-return)
- [Polarity is assigned, not asked for](#polarity-is-assigned-not-asked-for)
- [The one invariant: warned, never enforced](#the-one-invariant-warned-never-enforced)
- [`validate` and `sampleContext`](#validate-and-samplecontext)
- [`custom_template`](#custom_template)
- [Selecting one from the GUI](#selecting-one-from-the-gui)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Package diagram

A package of plain functions, drawn as one `<<static only>>` box. `Schedule` members it
reads are listed on the `Schedule` box.

```mermaid
classDiagram
    class strategy {
        <<static only>>
        +context(sch, params, rs)$
        +normalize(out, ctx, quiet)$
        +validate(fcn)$
        +sampleContext()$
        +custom_template(ctx)$
    }

    class Schedule {
        <<handle>>
        +Strategy = 'custom'
        +StrategyFcn
        +StrategyParams
        +Seed
        +normalizedRepetitions()
        +stream()
        +isIntermixed()
        +strategyLabel()
    }

    class StrategyFcn {
        <<user function>>
        +runs = f(ctx)
    }

    Schedule ..> strategy : build() calls context, then normalize
    Schedule --> StrategyFcn : called once per build()
    strategy ..> StimulusSet : context reads paramTable, IDs, durations
    App ..> strategy : validate at selection time
    strategy ..> StrategyFcn : validate calls it on sampleContext()
```

What happens inside `Schedule.build()` under `'custom'`:

```mermaid
sequenceDiagram
    participant S as Schedule.build
    participant C as strategy.context
    participant F as StrategyFcn
    participant N as strategy.normalize

    S->>S: rs = stream()
    S->>C: context(sch, StrategyParams, rs)
    C-->>S: ctx
    S->>F: out = StrategyFcn(ctx)
    F-->>S: vector | cell of vectors | struct
    S->>N: normalize(out, ctx)
    N-->>S: Runs, Polarities (canonical cells)
    Note over N: warns if an entry's count differs from ctx.repetitions
```

## The contract in one line

```matlab
function runs = my_strategy(ctx)   % a design in, the presentation order out
```

A strategy is a **pure function from a design to an order**. It is called **once per
`Schedule.build()`** and never during acquisition, so it may be as expensive as it likes,
and for the same reason it cannot react to data. Reacting to data is what an advance
criterion is for (see [[mabr.stim.advance|mabr.stim.advance-Class-Reference]]); the two
compose.

## Functions

| Function | Signature | What it does |
|---|---|---|
| `context` | `ctx = context(sch, params, rs)` | Build the one struct every strategy is called with |
| `normalize` | `[runs, pols] = normalize(out, ctx, quiet)` | Turn whatever a strategy returned into the canonical `{1 × nRuns}` cells `Schedule` holds |
| `validate` | `[ok, msg] = validate(fcn)` | Check a function against the contract before it is trusted with a session |
| `sampleContext` | `ctx = sampleContext()` | A representative context, for trying a strategy without building a bank |
| `custom_template` | `runs = custom_template(ctx)` | The copy-me stereotype, and a real strategy: one run per condition, loudest first per frequency |

## `context` — what a strategy is given

`context(sch, params, rs)` describes schedule `sch`'s design and merges `params` (from
`Schedule.StrategyParams`) underneath it. `params` defaults to `struct()`. `rs` defaults to
`sch.stream()`, but `Schedule.build` always passes the stream it is itself using: `stream()`
returns a *fresh* stream seeded the same way, so calling it twice under a fixed `Seed`
would hand the strategy the identical draws.

Defining it in one place is why every strategy sees the same named fields, and why
`validate` can build a representative design to test an unknown function against.

| Field | Kind | Meaning |
|---|---|---|
| `numStimuli` | design | Entries in the bank |
| `repetitions` | design | `[1 × n]` presentations owed per entry, from `Schedule.normalizedRepetitions()` (scalar expanded, negatives clamped, rounded). The multiset a strategy is expected to permute |
| `alternatePolarity` | design | `[1 × n]` logical, which entries alternate polarity |
| `IDs` | design | `{1 × n}` each entry's ID |
| `durations` | design | `[1 × n]` seconds, one presentation of each entry |
| `params` | design | The whole bank tabulated by `StimulusSet.paramTable`: `.Names`, `.Values [n × nP]`, `.Varying`, `.Units`, `.IDs` |
| `sampleRate` | timing | Hz, the DAC rate the plan is rendered at |
| `isi` / `isiMode` / `isiRange` / `minISI` / `meanISI` | timing | The spacing settings, as `Schedule` holds them |
| `silencePad` | timing | s of silence bracketing each run |
| `maxRunSamples` | timing | `Config.maxInputBufferLength`: the ring buffer holds **one** run |
| `randStream` | reproducibility | The schedule's own `RandStream`. **Shuffle with this** |
| *anything in `StrategyParams`* | yours | Passed through untouched under its own field name |

Design fields are written *over* `params`, so a knob in `StrategyParams` that shares a name
with a design field is overwritten by the design.

`ctx.params` is the field that makes a strategy readable. A bank almost never varies along
one dimension (the ordinary ABR run is a Frequency × Level grid), and it lets a strategy
sort, group, and select by those dimensions **by name** rather than by parsing IDs.

> ⚠️ **Leave headroom under `maxRunSamples`.** A rendered run also carries
> `2 × silencePad` and rounds up to whole frames. Roughly
> `numel(run) × meanISI × sampleRate` must stay under it (about 5.8 min at 192 kHz), or
> `Schedule.renderSpec` refuses the run with `mabr:stim:Schedule:tooLong`. Putting every
> presentation in one run is what makes this bite; split into several and the ceiling is
> per run.

## `normalize` — what a strategy may return

Write whichever shape is least effort for the design:

| Return | Means |
|---|---|
| A numeric vector | **One** run presenting those stimulus indices, in that order. The common case |
| `{seq1, seq2, …}` | That many runs, in that order. Use it to split a session into blocks the operator can stop between |
| `struct('Runs', …, 'Polarities', …)` | `.Runs` is either of the above; the optional `.Polarities` mirrors its shape. Only when placing polarity yourself |

Indices are 1-based into the bank `ctx` describes. What `normalize` does with the return:

- **Empty runs are dropped**, rather than streamed as a block of pure silence, which is not
  what any strategy means by returning one.
- **An empty return is a plan with nothing in it**, not an error. A strategy may conclude
  there is nothing to present, and `Schedule.build` treats that as it treats zero
  repetitions.
- **Structural faults are errors**, with an `mabr:stim:strategy:*` identifier: a run that
  is not numeric, a non-integer or non-finite index, an index off the end of the bank, a
  polarity count or length that does not match, a polarity that is not ±1. No design
  intends them, and none can be presented at all.

Logical vectors are accepted as runs and converted to double indices.

## Polarity is assigned, not asked for

Unless `.Polarities` is supplied, the *k*-th presentation of an entry flagged
`alternatePolarity` gets `+1` for odd *k* and `−1` for even *k*, **counted across the
whole plan** rather than restarted per run.

Two reasons that is the rule:

- **An entry spread over several runs still ends up balanced** between the two
  polarities, which is the entire reason for alternating them. An unbalanced split leaves
  exactly the stimulus artifact the alternation is meant to cancel.
- **It reproduces the built-in strategies bit-for-bit.** A custom reordering of a blocked
  or cycled plan gets the same signs the built-in would have given it.
  `verify_custom_strategy` asserts this by replaying each built-in's own sequence through
  a custom strategy.

Supplied polarities are taken at face value, checked only for shape and for being ±1.

## The one invariant: warned, never enforced

Every built-in strategy presents entry *i* exactly `repetitions(i)` times. The artifact
make-up budget, the progress tally, and the balance of an intermixed design all reason
about that. A custom plan that departs from it is **used as returned**, but `normalize`
logs a critical line naming up to four of the entries and the difference
(`#3 8kHz_90dB: 300 of 512`), because the overwhelmingly common cause is a bug in the
sequence, not a design.

Departing on purpose is a legitimate reason to write a strategy, so it is not refused.
`normalize(out, ctx, true)` suppresses the warning; `validate` passes it, since a strategy
being checked at selection time has not been asked to present anything yet.

## `validate` and `sampleContext`

`[ok, msg] = validate(fcn)` returns `ok = true` when `fcn` is a function handle that,
called with `sampleContext()`, returns something `normalize` can read as a plan. When `ok`
is false, `msg` is a one-line reason suitable for a dialog:

| `msg` | Cause |
|---|---|
| `Not a function handle.` | `fcn` is not a handle |
| `Errored when called with a context struct: …` | The strategy threw |
| `Did not return a usable plan: …` | `normalize` refused the return |
| `Returned runs and polarities of different lengths.` | Defensive; `normalize` guarantees they match |

Validation asks `normalize` rather than re-deriving the rules, so the two cannot drift. The
invariant warning is **not** a failure here.

`sampleContext()` returns a context of the same shape `context` builds, filled with a small
design that is deliberately awkward, because a design that is too tidy validates
strategies that would fail on a real one:

| Choice | Why |
|---|---|
| A 2 × 3 Frequency × Level bank: 8 and 16 kHz at 30, 60 and 90 dB | Two parameters, so a strategy that groups by one and orders by the other is exercised on both |
| **Unequal** repetitions, `[512 512 256 512 512 256]` | The commonest bug in a hand-written cycle is assuming every entry is owed the same count and dropping the remainder of the others |
| One entry alternating polarity | Polarity assignment is exercised on an entry that alternates and on ones that do not |
| 5 ms durations, 192 kHz, fixed ISI `1/21.1` s, `maxRunSamples = 2^26` | Representative timing |
| `randStream` seeded with `0` | Validating the same strategy twice gives the same answer even when it shuffles |

## `custom_template`

The copy-me stereotype: its header is the whole contract as comments, and its body is a
real strategy. **One run per condition, grouped by frequency ascending, loudest first
within each group.** On the sample design that is `8 kHz 90 dB`, `8 kHz 60`, `8 kHz 30`,
`16 kHz 90`, `16 kHz 60`, `16 kHz 30`.

None of the five built-ins can express it (`blocked` presents in bank order and the
shuffled ones scramble it), and it is what an ABR threshold series usually wants: the loud
conditions respond visibly, so a dead electrode or a slipped ear plug shows up in the first
minute rather than after twenty spent collecting noise near threshold. One run per
condition also keeps each saving to its own `.abr` and keeps early stop available, because
`Schedule.isIntermixed` asks the built plan and finds no run holding two stimuli.

A bank with no `Level` or `Frequency` parameter comes back in bank order. A strategy that
errors on a bank missing the field it hoped for is worse than one that degrades to the
obvious thing.

Its three rules, stated in its header:

1. **Shuffle from `ctx.randStream`**, never bare `randperm`/`rand`, so a plan never
   perturbs global `rng` and `Schedule.Seed` reproduces the whole session.
2. **Watch the run length** against `ctx.maxRunSamples`.
3. **Present each entry its `ctx.repetitions` count**, unless you mean not to.

## Selecting one from the GUI

The Presentation panel's **Strategy** dropdown ends in a **Custom function…** item. Pick
it, choose your function's `.m` file, and `mabr.ui.App` puts its folder on the path and
runs `validate` before accepting it, so a malformed strategy is refused at selection time
rather than at Start with the rig warmed up. Once accepted, the dropdown reads
`Custom: <name>`.

The choice is saved **by file** in a `.mabrcfg`, so it re-resolves next session. A file
that has moved, or no longer conforms, leaves the built-in strategy in place and says so,
rather than selecting a `custom` with nothing behind it.

A record names the function: `Schedule.strategyLabel()` gives `custom: my_strategy`, which
is what a `.stimlog`'s `Presentation.Strategy` holds.

## Error identifiers

From `normalize`, and so from `Schedule.build` under `'custom'`:

| Identifier | When |
|---|---|
| `mabr:stim:strategy:shape` | A struct return is not 1×1 with a `Runs` field, or `Runs`/`Polarities` is neither a vector nor a cell of vectors |
| `mabr:stim:strategy:polarityCount` | The number of polarity vectors differs from the number of runs |
| `mabr:stim:strategy:runType` | A run is not a numeric (or logical) vector |
| `mabr:stim:strategy:runIndex` | A run holds a non-integer or non-finite index |
| `mabr:stim:strategy:runRange` | A run references a stimulus outside `1..numStimuli` |
| `mabr:stim:strategy:polarityType` | A polarity vector is not numeric |
| `mabr:stim:strategy:polarityLength` | A polarity vector differs in length from its run |
| `mabr:stim:strategy:polarityValue` | A polarity holds something other than ±1 |

Raised by `Schedule` itself around the call:

| Identifier | When |
|---|---|
| `mabr:stim:Schedule:noStrategyFcn` | `Strategy = 'custom'` with no function handle in `StrategyFcn` |
| `mabr:stim:Schedule:strategyFcn` | The strategy threw; the message names it |

## Usage

Try a strategy at the command line, with no bank:

```matlab
ctx  = mabr.stim.strategy.sampleContext();
runs = mabr.stim.strategy.custom_template(ctx);
[runs, pols] = mabr.stim.strategy.normalize(runs, ctx);   % canonical cells
[ok, msg]    = mabr.stim.strategy.validate(@my_strategy);
```

A strategy of your own, with a knob, driven through a schedule:

```matlab
function seq = shuffled_subset(ctx)
    % One run: every entry at most ctx.cap times, shuffled reproducibly.
    reps = min(ctx.repetitions, ctx.cap);
    seq  = repelem(1:ctx.numStimuli, reps);
    seq  = seq(randperm(ctx.randStream, numel(seq)));
end
```

```matlab
cfg = mabr.Config;
sch = mabr.stim.Schedule(mabr.stim.demoStimuli(cfg), cfg);
sch.Strategy       = 'custom';
sch.StrategyFcn    = @shuffled_subset;
sch.StrategyParams = struct('cap', 128);   % arrives as ctx.cap
sch.Seed           = 3;
sch.build();              % logs that each entry got 128 of its 256, then uses the plan
sch.strategyLabel()       % 'custom: shuffled_subset'
sch.isIntermixed()        % true: one run holds every stimulus
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Extending MABR]] — writing a custom strategy, with worked examples
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — `Strategy`, `StrategyFcn`, `StrategyParams`, `isIntermixed`, `strategyLabel`
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — `paramTable`, the source of `ctx.params`
- [[mabr.stim.advance|mabr.stim.advance-Class-Reference]] — the other extension point, which does react to data
- [[Stimulus Pipeline]] — the built-in strategies in prose
- [[Verification Suite]] — `verify_custom_strategy`
