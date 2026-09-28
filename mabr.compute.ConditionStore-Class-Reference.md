# `mabr.compute.ConditionStore` Class Reference

Member-by-member reference for the per-condition sweep table the online analysis is
computed over:
[+mabr/+compute/ConditionStore.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/ConditionStore.m).

The store itself is a plain struct array; this class is only the static functions that
build one, add to one, and merge two. Read [[Compute Workers]] first, and
[[Online Analysis]] for what the table is plotted as.

## Table of contents

- [Class diagram](#class-diagram)
- [A value, shared by two processes](#a-value-shared-by-two-processes)
- [The two load-bearing rules](#the-two-load-bearing-rules)
- [Condition fields](#condition-fields)
- [Static methods](#static-methods)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member. There are no properties and no instances.

```mermaid
classDiagram
    class ConditionStore {
        <<static only>>
        +empty()$
        +newCondition()$
        +merge(store, c)$
        +fromBlock(block)$
        +fromLive(snap, stimuli)$
        +conditions(blocks, live)$
        +liveParams(stimuli, u)$
        +blockKey(block)$
        +blockParams(block)$
        +metaParams(m)$
        +paramNames(C)$
        +paramValue(c, name)$
        +roster(C)$
    }

    ConditionStore ..> Block : fromBlock
    ConditionStore ..> StimulusSet : liveParams
    MetricPlot ..> ConditionStore : builds its table
    compute_loop ..> ConditionStore : metrics worker's table
    AcqController ..> ConditionStore : fromBlock, sent via addCondition
    evaluateJobs ..> ConditionStore : evaluates over
```

## A value, shared by two processes

A **condition** is one stimulus ID with every artifact-clean sweep so far recorded for it,
the time base of those sweeps, and the informative parameters that place it on an axis.
The store is a plain struct array of them — a value, so a copy can travel to a worker or
sit in a window without either owning the other.

These functions were lifted whole from `mabr.ui.MetricPlot`, which used to hold them as
private statics, so that the window and the metrics worker build their tables by the
**same rules**. `mabr.ui.AcqController` turns each finalized block into a condition with
`fromBlock` and sends it to the metrics worker (`ComputeEngine.addCondition`), where
`compute_loop` merges it into the worker's own copy.

## The two load-bearing rules

- **`merge` accumulates.** A repeat or make-up run of a stimulus already in the store adds
  its sweeps (and its total and artifact counts) to that condition rather than replacing
  it, because it is more data for the same condition. A **different sweep length** means
  the window or the rate changed underneath, and then the newest wins outright.
- **`conditions` lets a live condition override** the finalized one of the same stimulus,
  so the point on the plot is the run in progress while there is one, and the
  authoritative block once there is not. The merge rule lives here alone, so the plot, the
  export, the worker and the tests agree.

`fromLive` deliberately **does not accumulate**: a live snapshot always describes one run,
and only while it streams, so it builds a fresh table every time. The finalized block is
where accumulation happens.

## Condition fields

| Field | Meaning |
|---|---|
| `Key` | The stimulus ID (`'stimulus'` if a block has none; `'stimulus <n>'` for a live one without a label) |
| `Label` | Same as `Key` |
| `Params` | Struct of the declared informative parameters, numeric scalars only |
| `Sweeps` | `[nSamples × nSweeps]` volts, **clean sweeps only** |
| `Time` | `[nSamples × 1]` s re onset — starts at `0` for a block, may start negative for a live condition |
| `SampleRate` | Hz |
| `NumTotal` | Sweeps acquired, rejected ones included |
| `NumArtifacts` | Sweeps rejected |
| `Live` | `true` for the run in progress |

## Static methods

| Method | What it does |
|---|---|
| `empty()` | A 0×0 struct array with the condition fields |
| `newCondition()` | One condition with neutral values (`SampleRate = 1`, counts `0`, `Live = false`) |
| `merge(store,c)` | Add `c`, accumulating into an existing condition of the same `Key` and sweep length — see [the rules](#the-two-load-bearing-rules). Returns the new store |
| `fromBlock(block)` | One finalized `mabr.data.Block` as a condition, built from `ADC.CleanSweepData`; `[]` when it has no clean sweeps |
| `fromLive(snap,stimuli)` | The run in progress as conditions, from an `AcqController.liveSnapshot`-shaped struct (`Sweeps` rows = sweeps, `Time`, `StimIndex`, `Bad`, `Stimuli`, `Labels`, `SampleRate`). Empty for `[]` |
| `conditions(blocks,live)` | Every condition a metric would be computed over, live overriding finalized by `Key` |
| `liveParams(stimuli,u)` | Informative parameters of stimulus `u`. `stimuli` is a `mabr.stim.StimulusSet`, or — on a worker, which holds no bank — a cell of the bank's `meta` structs indexed by stimulus, which is what `Cmd.RunStart` carries. Guarded: a bank swapped under a running window costs the point its parameters, not the window |
| `blockKey(block)` | `block.Stim.Meta.ID` as `char` |
| `blockParams(block)` | `metaParams(block.Stim.Meta)` |
| `metaParams(m)` | The names in `m.informativeParams` whose values are numeric scalars, as a struct (names passed through `matlab.lang.makeValidName`). Everything else in the metadata is still on the Block; it just cannot be plotted against |
| `paramNames(C)` | Every parameter any condition carries, in first-seen order — so `Frequency` stays ahead of `Level` if that is how the bank lists them |
| `paramValue(c,name)` | One parameter as `double`, or `NaN` |
| `roster(C)` | `{C.Key}` — the condition keys in table order, which is what a published column index in the [[mabr.compute.MetricBuffer\|mabr.compute.MetricBuffer-Class-Reference]] refers to |

## Usage

```matlab
C = mabr.compute.ConditionStore.empty();
for k = 1:numel(ctrl.Session.Blocks)
    c = mabr.compute.ConditionStore.fromBlock(ctrl.Session.Blocks(k));
    if ~isempty(c), C = mabr.compute.ConditionStore.merge(C, c); end
end

L = mabr.compute.ConditionStore.fromLive(ctrl.liveSnapshot(), ctrl.Stimuli);
A = mabr.compute.ConditionStore.conditions(C, L);   % what a metric sees

names = mabr.compute.ConditionStore.paramNames(A);  % e.g. {'Frequency','Level'}
lv    = arrayfun(@(c) mabr.compute.ConditionStore.paramValue(c,'Level'), A);
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — where the metrics worker keeps its copy
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — `evaluateJobs`, which evaluates over this table
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — the window that builds one of its own
- [[mabr.data.Block|mabr.data.Block-Class-Reference]] — what `fromBlock` reads
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — `meta` and `informativeParams`
- [[mabr.metrics.online|mabr.metrics.online-Class-Reference]] — the metrics computed from a condition
- [[Online Analysis]] — the table as a plot
