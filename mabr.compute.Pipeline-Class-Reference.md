# `mabr.compute.Pipeline` Class Reference

Member-by-member reference for the signal processing between the acquisition ring buffer
and everything that looks at it, in whichever process it runs:
[+mabr/+compute/Pipeline.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/Pipeline.m).

This page is the class card. For where it runs and who reads its results, read
[[Compute Workers]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [One implementation, any process](#one-implementation-any-process)
- [Incremental, and exact](#incremental-and-exact)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [What `step` returns](#what-step-returns)
- [What `finalize` returns](#what-finalize-returns)
- [The run info](#the-run-info)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one. Defaults are shown where they are a decision.

```mermaid
classDiagram
    class Pipeline {
        <<handle>>
        +Config
        +Window = [0 0.01]
        +Filters
        +LiveFilter
        +Artifacts
        +Gain = 1
        +Run = []
        +StepCount = 0
        #Configured
        #SweepState
        #BlockSeq
        #Filt
        #Bad
        #NumFiltered
        #Time
        #Idx
        #NeedRejudge
        +Pipeline(cfg)
        +configure(window, filters, artifacts, gain)
        +beginRun(runInfo)
        +endRun()
        +inRun()
        +step(rb)
        +sweeps()
        +finalize(rb, seq)
        #designLive()
        #invalidateFiltered()
        #filterRows(pre, post)
        #judge(post)
        #buildStats(R)
        +emptyStats(runId)$
        +emptyParts()$
        +compact_sweeps(src, onsets, sweepLen)$
    }

    Pipeline --> FilterPolicy : Filters, LiveFilter (designed at ADC rate)
    Pipeline --> ArtifactPolicy : Artifacts
    Pipeline ..> RingBuffer : reads
    Pipeline ..> extract_sweeps : incremental windowing
    AcqController --> Pipeline : owns one, steps it without a DSP worker
    compute_loop --> Pipeline : one per worker
    LiveBuffer ..> Pipeline : publishes step() output
```

## One implementation, any process

Everything MABR computes from recorded samples while a schedule runs is here, and only
here: sweep extraction, the display filter chain, the artifact preview, the onset-contrast
correlation, the per-condition running mean and spread the live view draws, and the
finalization DSP that turns a completed run into per-stimulus traces. It was lifted out of
`mabr.ui.AcqController`'s live tick and `finalize_run` so that **one object** can be
stepped by a compute worker (`mabr.compute.compute_loop`) or, with no worker, by the
controller itself.

That is why a controller built without workers — which is what every verification script
builds — is the in-process path by construction, and why `verify_compute_worker` can
demand the worker's statistics and finalization be **bit-identical** to this object run
over the same ring bytes in the test's own process.

## Incremental, and exact

`mabr.metrics.extract_sweeps` already caches the raw windowed sweeps in its cursor state and
windows only the newly completed ones. The pipeline keeps a parallel **filtered** cache
and passes only the new sweeps through the chain, so a cycle costs the sweeps that arrived
since the last one rather than the whole run so far.

That is bit-identical to filtering the whole matrix every time, because every stage works
on one sweep at a time: `filtfilt` treats columns independently
(`mabr.FilterPolicy.apply` is column-wise), the no-high-pass baseline removal is per
sweep, and both artifact criteria judge a sweep on its own samples.

What a `configure` call throws away depends on what changed:

| Change | Consequence on the next `step` |
|---|---|
| Filter chain or amplifier gain | Filtered cache dropped; every sweep refiltered |
| Analysis window | Cursor and cache dropped; sweeps re-extracted from the ring, which still holds the block |
| Artifact policy only | Cached sweeps **re-judged**, not refiltered |
| Nothing | Nothing — safe to call with the values already in force |

> 🔑 **The baseline and the response are filtered together**, as one contiguous segment
> per sweep. `extract_sweeps` takes the baseline as the samples immediately before the
> onset at the same stride, so `[pre post]` is one unbroken trace. Filtering it whole
> doubles the length available to `filtfilt` and keeps the edge transient in the baseline
> instead of on the first milliseconds of the response, where the early waves are.

The artifact flags `step` reports are a **preview**. The authoritative verdict is made in
`finalize`, on the decimated whole-trace filtered recording, and recorded in
`mabr.data.Recording.IsArtifact`. Both use the same policy and the same detector, so they
agree except where the two filterings differ on a marginal sweep. With the high pass
switched off the preview subtracts each sweep's own mean first, since nothing else would
remove a baseline offset.

## Properties

### `SetAccess = private`

| Property | Default / Type | Meaning |
|---|---|---|
| `Config` | `mabr.Config` | The rates and ring sizes this pipeline reasons with. `mabr.Config` if none is passed |
| `Window` | `[0 0.01]` s | Post-onset analysis window relative to the onset |
| `Filters` | `mabr.FilterPolicy` | The display chain as configured |
| `LiveFilter` | `mabr.FilterPolicy` | The same chain **designed at `Config.ADCSampleRate`**, the rate live sweeps arrive at. Designed when the policy changes, never inside `step` |
| `Artifacts` | `mabr.ArtifactPolicy` | The artifact criterion previewed live and applied at finalization |
| `Gain` | `1` | External amplifier gain (`mabr.AudioSettings.AmplifierGain`). Every signal sample read from the ring is divided by it, so sweeps, verdicts and finalized `Data` are volts at the electrodes. The timing channel is never scaled |
| `Run` | `[]` | The run info from `beginRun`; `[]` between runs, and `step` does nothing then |
| `StepCount` | `0` | Cycles performed since construction. A detector, not bookkeeping: a controller served by a DSP worker never steps its own pipeline, and a test reads that off this number |

### Private

`Configured`, `SweepState` (the `extract_sweeps` cursor and raw cache), `BlockSeq` (the
ring-buffer block the cache belongs to), `Filt` (`[nSweeps × 2L]` filtered `[pre post]`,
rows = sweeps), `Bad` (the preview, one per row), `NumFiltered`, `L` (samples in the
post-onset window), `Time` (`[1 × 2L]` s re onset, starting negative), `Idx` (the stimulus
behind each row), `NeedRejudge`.

## Methods

| Method | What it does |
|---|---|
| `Pipeline(cfg)` | Construct over a `mabr.Config` (default `mabr.Config`). Nothing is designed until `configure` |
| `configure(window,filters,artifacts,gain)` | Adopt the window, both policies and the gain. Any argument left empty keeps the value in force; `gain` is coerced through `mabr.AudioSettings.coerceGain`. Safe mid-run — see [above](#incremental-and-exact). A chain that cannot be designed falls back to an unfiltered live view and logs why, rather than taking acquisition down |
| `beginRun(runInfo)` | Start attributing sweeps to a run: resets the cursor and the filtered cache. See [the run info](#the-run-info) |
| `endRun()` | `Run = []` |
| `inRun()` | Is a run being attributed? |
| `step(rb)` | One cycle over a `mabr.acq.RingBuffer`: extract newly completed sweeps, filter and judge the new ones, return the run's statistics. `[]` while no sweep is complete or no run is in progress. Increments `StepCount` whenever a run is in progress |
| `sweeps()` | The filtered sweeps behind the last `step`: `.Y` `[nSweeps × 2L]` (rows = sweeps), `.t` `[1 × 2L]` s, `.bad`, `.stimIdx`, `.n`. For the consumers that need the matrix rather than its statistics — the in-process analysis snapshot and the metrics worker's condition table |
| `finalize(rb,seq)` | The DSP half of finalizing a completed run. See [what it returns](#what-finalize-returns) |

`step` extracts with a fixed onset threshold of `0.1` and a 2 ms shadow, the same values
`finalize` uses through `mabr.metrics.find_timing_onsets`. When `extract_sweeps` starts
over on a block boundary (a new `BlockSeq`, or a head that went backwards), the filtered
cache follows it, or it would describe sweeps that no longer exist.

## Static methods

| Method | What it does |
|---|---|
| `emptyStats(runId)` | The shape of a `step` struct with nothing in it (`NumSweeps = 0`). A DSP worker publishes it on a cycle with no complete sweep so its heartbeat stays visible to the client's watchdog. `runId` defaults to `0` |
| `emptyParts()` | A 0×0 struct array with the `F.Parts` fields |
| `compact_sweeps(src,onsets,sweepLen)` | Concatenate just the sweep windows at `onsets` into a new trace, returning `[data,newOnsets]`. How an intermixed run is split so each stimulus's `.abr` holds only its own sweeps |

## What `step` returns

**Sufficient statistics, never the sweep matrix.** Every band the live view can draw is a
function of `(mean, SD, n)` — see `mabr.metrics.band_from_stats` — so this is all a view
needs, and it is small enough to publish through a memory map twenty times a second.

| Field | Meaning |
|---|---|
| `RunId` | From the run info |
| `Time`, `NumSamples` | `[1 × 2L]` s re onset (starts negative), and its length |
| `Latest`, `LatestBad`, `LatestStim` | The most recent filtered sweep, its preview verdict, and the stimulus that evoked it |
| `Corr` | `mabr.metrics.partition_corr` over the clean sweeps (`0` with fewer than two) — what the correlation advance criterion judges |
| `NumSweeps`, `NumClean`, `NumArtifacts` | This run so far |
| `Stimuli` | `[1 × nStim]`, and row-aligned with it: |
| `Mean`, `SD` | `[nStim × 2L]` over each condition's clean sweeps (NaN where it has none) |
| `CondCounts` | `[nStim × 3]` — clean, total, rejected |

Sweeps are attributed by position: the k-th recorded onset is the k-th planned
presentation in `runInfo.StimIndex`, the same pairing finalization de-interleaves by. More
onsets than the plan should not happen; if it does, the extras go with the last planned
stimulus rather than inventing a condition for them.

## What `finalize` returns

`finalize` reads the whole retained block (`RingBuffer.readBlock`, chronological and
wrap-safe), recovers the onsets, decimates to the analysis rate with `resample`, divides by
`Gain`, splits by stimulus, filters and judges. A run can end early, so whichever of the
recorded onsets and the planned `seq` is shorter is trusted.

| Field | Meaning |
|---|---|
| `NumOnsets` | Onsets paired with a presentation (`0` = nothing recovered) |
| `OnsetsAll` | **Every** onset recovered, absolute, before trimming to the plan. More of these than presentations means spurious pulses — exactly the fault that shifts later sweeps onto the wrong condition — so the extras survive to be reported |
| `Seq` | `[1 × NumOnsets]` the stimulus behind each |
| `OnsetsRaw` | `[1 × NumOnsets]` absolute ring-buffer sample indices **at the DAC rate** — the numbering `Schedule`'s `ExpectedOnsets` uses, so `mabr.metrics.alignment_report` can hold the two against each other. Kept undecimated on purpose |
| `Filters` | `FilterPolicy.toStruct` of the chain the `Processed` traces were made with |
| `AmplifierGain` | The gain `Data` was divided by |
| `Parts` | One per stimulus present, in first-seen order: `Stimulus`, `Data` (single, decimated, raw), `Processed` (the same trace through the chain), `Onsets` (into `Data`), `SweepLength`, `Flags` (`IsArtifact` per onset), `Count` |

A homogeneous run keeps the continuous trace; an intermixed one keeps each stimulus's sweep
windows concatenated (`compact_sweeps`). Flags are mapped back through
`Recording.ValidSweeps`, so they stay aligned with the onsets even when a truncated run
left the last window short. Rejected sweeps are marked, never dropped.

The result is **plain data**, deliberately: it crosses a process boundary without
ceremony. `mabr.ui.AcqController.assemble_blocks` turns it into Recordings and Blocks,
installing each part's `Processed` trace with `mabr.data.Recording.withProcessed`, so no
consumer of a `Block` filters the trace again.

## The run info

`beginRun(runInfo)` takes a struct:

| Field | Required | Meaning |
|---|---|---|
| `StimIndex` | yes | `[1 × nPres]` the stimulus behind each planned onset |
| `RunId` | no (default `0`) | Any scalar naming the run; echoed in every `step` struct |
| `Stimuli` | no (default `unique(StimIndex,'stable')`) | The stimuli this run presents, in the order `step`'s per-condition rows come in |
| `Labels` | no | Their IDs |
| `Meta` | no | Stimulus metadata. The pipeline itself ignores it; the metrics worker uses it to place live conditions (see [[mabr.compute.ConditionStore\|mabr.compute.ConditionStore-Class-Reference]]) |

> ⚠️ The class help describes `Meta` as `{1 × nStim}` for the run's stimuli, but what
> `AcqController` actually sends the workers is the **whole bank's** `meta` structs, indexed
> by stimulus index — which is what `ConditionStore.liveParams` expects.

## Errors

| Identifier | Raised by |
|---|---|
| `mabr:compute:Pipeline:runInfo` | `beginRun` without a struct holding `StimIndex` |
| `mabr:compute:Pipeline:notConfigured` | `step` before any `configure` |

## Usage

The in-process path, exactly as `verify_compute_worker` Part C uses it to check a worker:

```matlab
cfg = mabr.Config;
p   = mabr.compute.Pipeline(cfg);
p.configure([0 0.01], mabr.FilterPolicy, mabr.ArtifactPolicy);

info = struct('RunId',1, 'StimIndex',seq, 'Stimuli',unique(seq,'stable'));
p.beginRun(info);

stats = p.step(eng.RingBuffer);     % [] until a sweep is complete
if ~isempty(stats)
    plot(stats.Time*1e3, stats.Mean.');
end

S = p.sweeps();                      % the matrix behind it, rows = sweeps
F = p.finalize(eng.RingBuffer, seq); % plain parts, one per stimulus
p.endRun();
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — the worker that steps one
- [[mabr.compute.LiveBuffer|mabr.compute.LiveBuffer-Class-Reference]] — where `step`'s struct is published
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — steps its own when there is no DSP worker; `assemble_blocks` consumes `finalize`
- [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]], [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]] — the two policies it applies
- [[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]] — what it reads
- [[mabr.metrics|mabr.metrics-Class-Reference]] — `extract_sweeps`, `find_timing_onsets`, `partition_corr`, `band_from_stats`
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]] — `updateStats` draws `step`'s output
