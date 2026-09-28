# `mabr.metrics.online` Package Reference

The metrics that the online analysis window plots across stimulus conditions, and the
single struct every one of them is called with. Source:
[+mabr/+metrics/+online/](https://github.com/dstolz/MABR/tree/master/%2Bmabr/%2Bmetrics/%2Bonline).

Read [[Online Analysis]] first for the window these feed
([[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]]). For writing your own
metric, see [[Extending MABR]].

## Table of contents

- [Class diagram](#class-diagram)
- [One contract, and a custom metric is a peer](#one-contract-and-a-custom-metric-is-a-peer)
- [`catalog`](#catalog)
- [`context`](#context)
- [`validate`](#validate)
- [`custom_template`](#custom_template)
- [`sampleContext`](#samplecontext)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

The package is a set of functions, not a class. The arrows show who calls what.

```mermaid
classDiagram
    class online {
        <<static only>>
        +catalog(key)$
        +context(sweeps, t, Fs, info)$
        +validate(fcn)$
        +custom_template(ctx)$
        +sampleContext()$
    }

    MetricPlot ..> online : catalog, validate on selection
    evaluateJobs ..> online : context, then Fcn(ctx)
    compute_loop ..> online : catalog on the metrics worker
    online ..> metrics : snr, mean_pairwise_corr, find_peaks
```

How a metric value is produced, whoever evaluates it:

```mermaid
flowchart LR
    CS["ConditionStore<br/>clean sweeps per condition"] --> CTX["context(sweeps, t, Fs, info)"]
    CTX --> F["Fcn(ctx)<br/>built-in or custom"]
    F --> V["one scalar<br/>NaN = not yet"]
    V --> MP["MetricPlot<br/>one point per condition"]
```

## One contract, and a custom metric is a peer

A metric is a **pure function of one struct**: `v = Fcn(ctx)`, returning one numeric
scalar. `ctx` is built by `context`, and the built-in metrics receive exactly the same
struct a user's function does. A custom metric is therefore a peer of the built-ins, not
a special case.

- **`NaN` is a valid answer.** It means "not enough data yet", and the plot draws a gap.
- **No side effects**: no figures, no files, no persistent state. A metric is called once
  per condition per refresh (1 s by default).
- **Where it runs.** `mabr.compute.evaluateJobs` builds the context and calls the
  function. With the compute workers on, it runs on the **metrics worker**, which is the
  process user-supplied metrics run in, so a hung one costs its window and nothing else.
  Without the workers, the window evaluates in the GUI process
  (`MetricPlot.localValues`). Either way the value is accepted only if it is one numeric
  or logical scalar, and a metric that throws costs its own point, not the pass.
- **Values come back in the unit the metric advertises**, not in volts. A metric that says
  µV returns µV. The plot labels its axis from `Units` and exports the same numbers, so
  there is no scaling step downstream to get wrong.

## `catalog`

```matlab
C = mabr.metrics.online.catalog        % struct array, every built-in, in menu order
e = mabr.metrics.online.catalog(key)   % one entry
```

Each entry has `Key` (short identifier, saved in window prefs and `.mabrcfg` files),
`Name` (menu and axis label), `Units`, `Summary` (tooltip) and `Fcn` (`v = Fcn(ctx)`).
An unknown key throws `mabr:metrics:online:catalog:unknown`.

| `Key` | `Name` | `Units` | Computes |
|---|---|---|---|
| `rms` | RMS amplitude | `uV` | RMS of the averaged response (`ctx.Mean`) in the window |
| `p2p` | Peak-to-peak | `uV` | `max(Mean) - min(Mean)` |
| `peak` | Peak amplitude | `uV` | `max(abs(Mean))` |
| `latency` | Peak latency | `ms` | Time of the **most prominent** peak of the average, measured from stimulus onset (`find_peaks`, up to 10 peaks, ranked by prominence). With no turning point in the window it falls back to the segment maximum |
| `corr` | Sweep correlation | `r (Fisher z)` | `mabr.metrics.mean_pairwise_corr`: the mean Fisher-z of all pairwise sweep correlations |
| `splithalf` | Split-half correlation | `r` | Pearson r between the odd-sweep and even-sweep averages |
| `snr` | SNR | `dB` | `mabr.metrics.snr`: plus/minus averaging |
| `noise` | Residual noise | `uV` | RMS of the odd-minus-even average difference, which is what is left after averaging |
| `area` | Rectified area | `uV*ms` | `trapz(Time, abs(Mean))` across the window |
| `sweeps` | Clean sweeps | `count` | `ctx.NumSweeps` |
| `artifacts` | Artifact rate | `%` | `ctx.ArtifactRate` |

The metrics that need a spread (`corr`, `splithalf`, `snr`, `noise`) return `NaN` for
fewer than two sweeps. `latency` needs at least three samples.

> 🔑 **Latency ranks peaks by prominence, not by position or height.** That is what
> [[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]]'s auto-detect ranks
> by, so a latency picked here agrees with one picked there. It also uses the same
> fallback: a latency at the window edge is what tells the operator the window is wrong.

Between processes, a built-in is named by its **position** in this array:
`mabr.compute.RequestBuffer`'s per-slot `MetricIdx` indexes it, and both the GUI and the
metrics worker call `catalog()` from the same code. What is saved in prefs and
configuration files is the `Key`, not the position.

Where a tested function already exists (`snr`, `mean_pairwise_corr`, `find_peaks`), the
built-in calls it rather than reimplementing it, so a number in this window and the same
number in a saved `Block` cannot disagree. See [[mabr.metrics|mabr.metrics-Class-Reference]].

## `context`

```matlab
ctx = mabr.metrics.online.context(sweeps, t, Fs, info)
```

| Input | Meaning |
|---|---|
| `sweeps` | `[nSamples x nSweeps]`: the condition's **artifact-clean** sweeps, in volts, filtered by whatever `mabr.FilterPolicy` was in force. One column per sweep |
| `t` | `[nSamples x 1]` time of each row in **seconds** from stimulus onset. It may start negative: live sweeps carry the pre-onset baseline, while a finalized `Recording` starts at the onset |
| `Fs` | Sample rate of those samples (the ADC rate) |
| `info` | Optional struct: `Window` (`[t0 t1]` ms, default all), `Label`, `ID`, `Params`, `NumTotal` (sweeps acquired, including rejected ones), `NumArtifacts`, `Live` |

The returned `ctx`, which is what a metric sees:

| Field | Content |
|---|---|
| **Windowed** | *(what a metric normally measures)* |
| `Sweeps` | `[nWinSamples x nSweeps]` volts, the rows inside `Window` |
| `Mean` | `[nWinSamples x 1]` their mean, volts (`NaN`s when there are no sweeps) |
| `Time` | `[nWinSamples x 1]` **milliseconds** from onset |
| `SampleRate` | Hz |
| **Unwindowed** | |
| `AllSweeps` / `AllTime` | Every sample handed in, with `AllTime` in ms |
| `Baseline` | `[nPre x nSweeps]`: the samples **before** the onset. Empty when the sweeps start at the onset (a finalized `Recording`) |
| **Bookkeeping** | |
| `NumSweeps` | Clean sweeps contributing to `Mean` |
| `NumTotal` / `NumArtifacts` | From `info`. They default to `NumSweeps` and `0` |
| `ArtifactRate` | `100 * NumArtifacts / NumTotal`, or `NaN` with no sweeps |
| `Label` / `ID` | What the condition is called (`char`) |
| `Params` | Struct of its informative parameters, e.g. `ctx.Params.Level` |
| `Live` | `true` while the run producing it is still streaming |
| `Window` | `[t0 t1]` ms as applied |

Decisions built into it:

- **Time is in milliseconds, not seconds.** A latency, the one thing a metric reports in
  time, is quoted in ms everywhere else in MABR: the trace inspector, the wave table, and
  the live view's time base. A metric returning seconds would be wrong by a factor of a
  thousand in a plot nobody would think to check.
- **No sweeps is not a mean of zero.** `Mean` is `NaN`, which every built-in already treats
  as "nothing to report yet".
- **A window that selects nothing selects everything.** An empty window would measure
  nothing, so `context` falls back to all rows. A missing or non-finite `Window` means
  the full span.

## `validate`

```matlab
[ok, msg] = mabr.metrics.online.validate(fcn)
```

This checks a function against the contract before a plot is trusted with it.
`MetricPlot` runs it the moment a custom metric is picked, so a malformed one is refused
at selection time rather than throwing on every refresh for the rest of the session.
`fcn` is called once with `sampleContext()`.

| Refused when | `msg` |
|---|---|
| `fcn` is not a function handle | `Not a function handle.` |
| It errors | `Errored when called with a context struct: ...` |
| It returns something non-numeric | `Must return a number (got a non-numeric value).` |
| It returns more than one value | `Must return a single value; got [r c].` |

`NaN` and logical scalars pass. `validate` cannot tell whether a function is slow or
impure. A metric that hangs is the metrics worker watchdog's job (see
[[Compute Workers]]).

## `custom_template`

```matlab
v = mabr.metrics.online.custom_template(ctx)
```

A copy-me template. Copy the file, rename both the file and the function, and pick it
from an analysis window's **Metric** menu. Its header restates the contract and the
`ctx` fields. The body is a worked example you replace: the RMS of the average over the
first 5 ms of the window, divided by the residual (odd-minus-even) noise. It returns
`NaN` with fewer than two sweeps or zero noise.

## `sampleContext`

```matlab
ctx = mabr.metrics.online.sampleContext()
```

A representative context, i.e. what a metric would see partway through a real run. It
has 64 clean sweeps of a decaying 750 Hz evoked-looking response on deterministic noise,
at 12 kHz, with a 10 ms pre-onset baseline, windowed to `[0 10]` ms. `Label` is
`'8 kHz, 60 dB'`, `Params` is `struct('Frequency',8,'Level',60)`, `NumTotal` is 67 with
3 artifacts, and `Live` is `true`.

It is **deterministic** (no `rng`), so a metric that passes validation once passes it
again. It exists so that `validate` has something realistic to test against. A metric
that indexes a field, windows a trace or divides by a sweep count is actually exercised
doing so. You can also use it to develop a metric at the command line with no
acquisition.

## Usage

```matlab
C = mabr.metrics.online.catalog;
{C.Key}                                     % the built-ins, in menu order

ctx = mabr.metrics.online.sampleContext;
e   = mabr.metrics.online.catalog('latency');
e.Fcn(ctx)                                  % ms re onset

% a custom metric: N1 amplitude in uV, 1-3 ms
my = @(ctx) min(ctx.Mean(ctx.Time >= 1 & ctx.Time <= 3))*1e6;
[ok,msg] = mabr.metrics.online.validate(my);

% a context from your own sweeps
ctx = mabr.metrics.online.context(X, t_s, 12000, struct('Window',[0 8]));
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Online Analysis]]: the window these metrics are plotted in
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]]: selects, validates and plots them
- [[mabr.compute.ConditionStore|mabr.compute.ConditionStore-Class-Reference]]: the condition table a context is built from
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]]: the metrics worker, and `evaluateJobs`
- [[mabr.metrics|mabr.metrics-Class-Reference]]: the functions the built-ins delegate to
- [[Extending MABR]]: writing a custom metric
- [[Verification Suite]]: `verify_metric_plot`
