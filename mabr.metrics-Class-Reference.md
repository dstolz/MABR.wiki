# `mabr.metrics` Package Reference

`mabr.metrics` is a set of small, pure, tested functions: sweep extraction from the ring
buffer, the onset-contrast correlation, artifact judgement, error-band arithmetic, and
the summary numbers a `Block` reports. Source:
[+mabr/+metrics/](https://github.com/dstolz/MABR/tree/master/%2Bmabr/%2Bmetrics).

These functions are the single source of truth that the live view, the compute workers,
finalization, the online analysis window and the offline classes all call. For where
they sit in acquisition, read [[Acquisition Engine]] and [[Compute Workers]] first. The
online-analysis metrics are a subpackage with its own page:
[[mabr.metrics.online|mabr.metrics.online-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Why these are functions, and which way round the matrix goes](#why-these-are-functions-and-which-way-round-the-matrix-goes)
- [Sweep extraction](#sweep-extraction)
- [Alignment](#alignment)
- [Artifacts](#artifacts)
- [Error bands](#error-bands)
- [Summary metrics](#summary-metrics)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

The package is a collection of functions, not a class. The box below lists them, and
the arrows show their main callers.

```mermaid
classDiagram
    class metrics {
        <<static only>>
        +find_timing_onsets(timing, shadowSamples, threshold)$
        +extract_sweeps(rb, params, state)$
        +alignment_report(expected, recovered, tolerance)$
        +partition_corr(preSweep, postSweep)$
        +detect_artifacts(D, mode, threshold)$
        +error_band(Y, mode, conf)$
        +band_from_stats(sd, n, mode, conf)$
        +band_edges(Y, mode, conf, nBoot, seed)$
        +t_quantile(p, nu)$
        +mean_pairwise_corr(D)$
        +rms_metric(D)$
        +snr(D)$
        +find_peaks(meanTrace, npeaks, findNegative)$
    }

    Pipeline ..> metrics : extract_sweeps, find_timing_onsets, partition_corr
    AcqController ..> metrics : alignment_report, find_timing_onsets
    ArtifactPolicy ..> metrics : detect_artifacts
    LivePlot ..> metrics : error_band, band_from_stats
    TraceOrganizer ..> metrics : band_edges, find_peaks
    TraceInspector ..> metrics : find_peaks
    Block ..> metrics : mean_pairwise_corr, rms_metric, snr
    PermTest ..> metrics : t_quantile
    online ..> metrics : catalog delegates here
```

How the chain of functions runs from the ring buffer to what is drawn:

```mermaid
flowchart LR
    RB["RingBuffer<br/>timing + signal"] --> FTO[find_timing_onsets]
    FTO --> ES[extract_sweeps]
    RB --> ES
    ES -->|"pre, post<br/>[nSweeps x nSamples]"| PC["partition_corr<br/>advance criterion"]
    ES --> DA["detect_artifacts<br/>via ArtifactPolicy"]
    ES --> EB["error_band /<br/>band_from_stats"]
    EB --> TQ[t_quantile]
    FTO --> AR["alignment_report<br/>vs ExpectedOnsets"]
```

## Why these are functions, and which way round the matrix goes

Every function here is **pure**: it takes arrays and returns arrays, with no handles,
state or figures. The one exception is `extract_sweeps`, which reads the ring buffer and
carries an explicit cursor. Because they are pure, the same number cannot come out
differently in two places. A saved `Block`'s `snr` and the online window's `SNR` are the
same function applied to the same kind of matrix.

> ⚠️ **The functions do not all use the same orientation.** Check before you pass a
> matrix.

| Rows = sweeps, `[nSweeps x nSamples]` | Columns = sweeps, `[nSamples x nSweeps]` |
|---|---|
| `extract_sweeps` (outputs), `partition_corr`, `error_band`, `band_edges`, `band_from_stats` (one row per **condition**) | `detect_artifacts`, `mean_pairwise_corr`, `rms_metric`, `snr`, `find_peaks` (a single vector) |

The first group serves the live path, where `extract_sweeps` stacks sweeps as rows. The
second takes the orientation of `mabr.data.Recording.SweepData`, which is also the
orientation of the whole `+mabr/+analysis` package.

## Sweep extraction

### `find_timing_onsets`

```matlab
idx = mabr.metrics.find_timing_onsets(timing, shadowSamples, threshold)
```

| Argument | Default | Meaning |
|---|---|---|
| `timing` | | Timing-channel vector. Only its **positive** part is used |
| `shadowSamples` | `1` | Minimum spacing between onsets. Closer onsets merge and the earliest is kept |
| `threshold` | `0.1` | Detection level |
| `idx` (returned) | | 1-based indices of the **first sample at or above threshold on each rising edge**. Returns `[]` for a vector shorter than two samples |

It detects the first sample to reach the threshold rather than an edge, so it works on
both the clean synthesized pulses of Test Mode and the smeared pulses that come back
through hardware.

> 🔑 **A vector that starts above threshold reports an onset at sample 1.** That is the
> correct answer for a vector read on its own. It is the **wrong** answer at an
> incremental slice boundary, where it is the middle of a pulse already counted. Only the
> caller knows the sample before the slice, so `extract_sweeps` handles it (see below).
> Do not rely on `shadowSamples` to cover it.

### `extract_sweeps`

```matlab
[preSweep, postSweep, onsets, state, tvec] = mabr.metrics.extract_sweeps(rb, params, state)
```

This slices pre- and post-onset windows out of the acquisition ring buffer
**incrementally**. It rewrites the legacy `abr.Runtime.extract_sweeps` with **explicit**
state in place of a persistent variable, so the caller owns the cursor. Each call finds
onsets only in the newly arrived region and windows only the newly completed sweeps.
The full accumulated matrices are rebuilt from the cache rather than re-read from the
memmap.

| Input | Meaning |
|---|---|
| `rb` | Anything exposing `WriteHead`, `BlockSeq`, `MaxLength`, `readTiming(lo,hi)` and `readSignalAt(idx)`, normally a read-only [[mabr.acq.RingBuffer\|mabr.acq.RingBuffer-Class-Reference]] |
| `params.SampleRate` | Hz, the ring-buffer (DAC) rate |
| `params.window` | `[t0 t1]` **seconds** relative to onset |
| `params.decimation` | Positive integer stride applied to the windows |
| `params.threshold` | Optional, default `0.1` |
| `params.shadow` | Optional, default `0.002` s |
| `state` | Carried across calls. Pass `[]` or `struct()` to reset |

| Output | Meaning |
|---|---|
| `preSweep` / `postSweep` | `[nSweeps x nSamples]` baseline and response windows. Empty until a sweep is complete |
| `onsets` | `[nSweeps x 1]` absolute onset sample indices for this block |
| `state` | Fields `onsets`, `lastHead`, `blockSeq`, `nWindowed`, `preCache`, `postCache`, `onsetCache` |
| `tvec` | `.pre` and `.post`, the time in **seconds** of each column. The two are contiguous, so `[tvec.pre tvec.post]` is one unbroken time base that starts negative |

Behaviour that matters:

- **The one-sample-before check.** When a slice's first onset is at sample 1 and the
  sample just before the slice was already at or above threshold, that onset is dropped.
  It is the middle of a pulse counted last time. A timing pulse spans its whole
  presentation (5 to 8 ms), which is routinely longer than the 2 ms shadow, so the shadow
  cannot be relied on to remove the duplicate. Without this check the live sweep count
  inflated (**56 sweeps for 48 presentations** in `verify_stimulus_alignment` Part F,
  which is the regression test). And because the k-th onset is paired with the k-th
  planned presentation, every later sweep shifted onto the wrong condition. This only
  ever affected the live path: finalization reads the whole block in one call, so saved
  `.abr` files were never wrong.
- **The baseline has the response's length.** It is the same number of decimated samples,
  taken immediately before the onset at the same stride (`-df*(L:-1:1)`). Pre and post
  therefore always share a column count, which `partition_corr` requires, and together
  they form one segment that can be filtered in one pass.
- **State resets on a new block.** A change in `BlockSeq`, or a write head that moved
  backwards, clears the cursor and the cache.
- **A sweep is windowed only once its whole response has been recorded.** A sweep whose
  baseline has already been overwritten in the ring is skipped.

## Alignment

### `alignment_report`

```matlab
R = mabr.metrics.alignment_report(expected, recovered, tolerance)
```

This compares the onsets a run **rendered** (`Schedule.renderSpec`'s `ExpectedOnsets`)
with the onsets the timing channel gave back, as absolute ring indices. It is pure
arithmetic on two index vectors, so it can be tested on its own or run over a saved plan
after the fact. `tolerance` is in samples and defaults to `0`. In Test Mode the DAC frame
is the ADC frame, so one sample of drift is a defect.

| Field | Meaning |
|---|---|
| `NumExpected` / `NumRecovered` | Presentations planned, and pulses recovered |
| `NumCompared` | `min` of the two |
| `Truncated` | Fewer came back than were planned. **Not a fault on its own**: a run stopped early plays fewer presentations |
| `Offset` | The constant lag in samples: the **mode** of the per-onset differences, so one spurious pulse cannot move it. `0` in loopback, the loop-back latency on a rig, and `NaN` when nothing was recovered |
| `Jitter` | The largest departure from `Offset`. **This is the number that matters.** A constant offset is a cable. A varying one means sweeps are attributed to the wrong condition |
| `Extra` | Pulses beyond the plan. This is a fault however small, because it shifts the pairing, so it is counted rather than trimmed away |
| `Aligned` | `Jitter <= tolerance`, `Extra == 0`, and at least one onset recovered |
| `Summary` | One line for a status bar or a log |

`mabr.ui.AcqController.alignmentCheck` is the caller. It applies 0 samples in Test Mode
and 50 µs on a rig, and adds the waveform comparison that Test Mode makes possible. See
[[Test Mode]].

### `partition_corr`

```matlab
R = mabr.metrics.partition_corr(preSweep, postSweep)
```

The onset-contrast correlation that drives the correlation-threshold advance criterion.
It is the odd/even split-half correlation of the post-onset response minus that of the
pre-onset baseline, floored at `0`. Inputs are `[nSweeps x nSamples]` with equal column
counts, exactly as `extract_sweeps` returns them. It follows Arnold et al. (1985),
*Ear & Hearing* 6(3):144–150, and is ported unchanged from the legacy ControlPanel.

## Artifacts

### `detect_artifacts`

```matlab
[tf, feature] = mabr.metrics.detect_artifacts(D, mode, threshold)
```

| `mode` | Rejects a sweep (column of `D`) when |
|---|---|
| `'none'` | never |
| `'voltage'` | any sample leaves `±threshold`. This catches movement, electrode pops and stimulator breakthrough |
| `'rms'` | the sweep's RMS exceeds `threshold`. This catches sustained contamination such as muscle activity |

`feature` is the per-sweep value that was compared: `max(abs(...))` or the RMS. Both
criteria are absolute thresholds on the sweep **as supplied**, so pass the **filtered**
sweeps; drift in an unfiltered trace trips a voltage threshold by itself. A `NaN` sweep
is not flagged, because `NaN > threshold` is false. `mabr.ArtifactPolicy.detect` is the
caller. The offline, distribution-relative counterpart is
[[mabr.analysis.Artifacts|mabr.analysis.Artifacts-Class-Reference]].

## Error bands

| Function | Returns |
|---|---|
| `hw = error_band(Y, mode, conf)` | Half-width about `mean(Y,1)`, with `Y` as `[nSweeps x nSamples]` |
| `hw = band_from_stats(sd, n, mode, conf)` | The same half-width from `sd` (`[nConds x nSamples]`, each row `std(Y,0,1)`) and `n` (a scalar, or one count per row) |
| `[lo, hi] = band_edges(Y, mode, conf, nBoot, seed)` | Signed **offsets** of the lower and upper edge from the mean. Adds the asymmetric `'boot'` |

`mode` defaults to `'sem'` and `conf` to `0.95`:

| `mode` | Half-width | Claims |
|---|---|---|
| `'std'` | sample SD across sweeps | how much a **single sweep** varies. It does not shrink as sweeps accumulate |
| `'sem'` | `std / sqrt(n)` | how well the **mean** is pinned down |
| `'ci'` | `t_quantile(1-(1-conf)/2, n-1) * sem` | parametric CI of the mean. Student's t keeps a band over the first few sweeps honest about how little it knows |
| `'boot'` | `band_edges` only | percentile bootstrap CI of the mean: `nBoot` (default `1000`) resamples, drawn from a fixed `seed` (default `0`) |
| `'none'` | all `NaN` | no band |

> 🔑 **`band_from_stats` is bit-identical to `error_band`.** `error_band(Y,mode,conf)` is
> exactly `band_from_stats(std(Y,0,1), size(Y,1), mode, conf)`, term for term and in the
> same order. The split exists so a view that holds only a condition's mean, SD and
> count can draw the same band **to the bit**. That view is the live view, once the DSP
> runs on the compute worker and no sweep matrix exists in the GUI process.

Behaviour shared by all three:

- **Fewer than two sweeps gives `NaN`, never zero.** `NaN` draws as no band. A band of
  zero width would claim perfect precision from a single observation.
- **`band_edges` returns offsets, not absolute edges.** The caller may be drawing a
  shifted mean (a detrended or smoothed display trace), and the band must stay on the
  trace actually on screen.
- **The bootstrap seed is fixed so a redraw does not make the band breathe.** The band is
  a property of the sweeps; a reader must not be able to move it by resizing a window.
  Each resample is one row of a single matrix product over resample **counts**. The
  quantiles use linear interpolation, the same convention as
  `mabr.analysis.Threshold`'s `percentile`. No Statistics toolbox is needed.
- **These are display statistics.** Nothing here is recorded.

### `t_quantile`

```matlab
t = mabr.metrics.t_quantile(p, nu)
```

Student's t inverse CDF without the Statistics toolbox, which `mabr.Config` deliberately
does not require. It is **exact**, not an approximation: `nu/(nu + T^2) ~ Beta(nu/2, 1/2)`,
solved with core MATLAB's `betaincinv`. `p` and `nu` combine by implicit expansion.
Degenerate inputs return `NaN` rather than erroring, because the caller is a 20 Hz redraw
and a band that cannot be computed should simply not be drawn. Degenerate means `p`
outside `(0,1)`, `nu <= 0`, or a non-finite value. `t_quantile(0.975,10)` is `2.2281`.
It is also used by `mabr.analysis.PermTest` and `mabr.analysis.Plot.bandHalfWidth`.

## Summary metrics

These are what `mabr.data.Block.computeMetrics` records. The online catalog calls them
too.

| Function | Input | Returns |
|---|---|---|
| `r = mean_pairwise_corr(D)` | `[nSamples x nSweeps]` | The mean **Fisher-z** of every pairwise sweep correlation. It is not back-transformed. Returns `0` for fewer than two sweeps. Ported from `abr.ABR.analysis('corr')` |
| `r = rms_metric(D)` | `[nSamples x nSweeps]` | The mean of each sweep's RMS. `NaN` when empty. Named so it does not shadow `rms` |
| `r = snr(D)` | `[nSamples x nSweeps]` | `20*log10(rms(mean) / rms(odd mean - even mean))` in dB. The odd-minus-even difference cancels the time-locked response and leaves the noise. `NaN` for fewer than two sweeps |
| `r = find_peaks(meanTrace, npeaks, findNegative)` | A vector | A struct with `pks`, `locs`, `w` and `p` from `findpeaks(...,'NPeaks',npeaks)`. `npeaks` defaults to `5`. With `findNegative = true` it finds troughs, and `pks` stay negative. Named so it does not shadow `findpeaks` |

## Errors

| Identifier | Raised by |
|---|---|
| `mabr:metrics:detect_artifacts:mode` | an unknown `mode` |
| `mabr:metrics:error_band:mode` | an unknown band statistic (also raised from `band_from_stats`, which `error_band` delegates to) |
| `mabr:metrics:error_band:conf` | `'ci'` with `conf` outside `(0,1)` |
| `mabr:metrics:band_from_stats:count` | `n` is neither a scalar nor one count per row |
| `mabr:metrics:band_edges:conf` | `'boot'` with `conf` outside `(0,1)` |

## Usage

```matlab
% onsets and sweeps, incrementally, as the live path does
params = struct('SampleRate',192000,'window',[0 0.010],'decimation',16);
state  = [];
[pre,post,onsets,state,tvec] = mabr.metrics.extract_sweeps(rb,params,state);
R = mabr.metrics.partition_corr(pre,post);

% did the recording land where the plan put it?
rep = mabr.metrics.alignment_report(spec.ExpectedOnsets, onsets, 0);
disp(rep.Summary)

% a 95% CI band, from sweeps or from statistics alone -- identical
hw1 = mabr.metrics.error_band(post,'ci',0.95);
hw2 = mabr.metrics.band_from_stats(std(post,0,1),size(post,1),'ci',0.95);
isequal(hw1,hw2)                                   % true

% per-sweep judgement and summary numbers take [nSamples x nSweeps]
isArt = mabr.metrics.detect_artifacts(post.','voltage',100e-3);
snrDB = mabr.metrics.snr(post(~isArt,:).');
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[mabr.metrics.online|mabr.metrics.online-Class-Reference]]: the online-analysis metric catalog built on these
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]]: the main caller of the extraction functions
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]]: `alignmentCheck`, `verifyTimingLoop`
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]]: wraps `detect_artifacts`
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]]: `error_band` and `band_from_stats`
- [[mabr.data.Block|mabr.data.Block-Class-Reference]]: `computeMetrics`
- [[Acquisition Engine]], [[Compute Workers]], [[Test Mode]]
- [[Verification Suite]]: `verify_stimulus_alignment` (Part F is the slice-boundary regression), `verify_test_mode`, `verify_artifact_rejection`
