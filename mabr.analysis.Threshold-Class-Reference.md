# `mabr.analysis.Threshold` Class Reference

Response detection for one condition and threshold estimation for one level series.
The two halves are kept deliberately separate:
[+mabr/+analysis/Threshold.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/Threshold.m).

Read [[Offline Analysis Classes]] first. This page covers the class member by member.

## Table of contents

- [Class diagram](#class-diagram)
- [Two halves, one unit each](#two-halves-one-unit-each)
- [What `Criterion` means](#what-criterion-means)
- [The four models](#the-four-models)
- [Static methods](#static-methods)
- [The fit output struct](#the-fit-output-struct)
- [Contract](#contract)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member and `#` a private one. The class holds no state.

```mermaid
classDiagram
    class Threshold {
        <<static only>>
        +detect(X, opts)$
        +fit(x, y, opts)$
        +estimate(levels, det, opts)$
        +logisticIRLS(x, y, w, ridge)$
        +sigmoidFit(x, y, w, asymptotes)$
        +isotonicPAV(x, y, w)$
        #fitLogistic(out, x, y, w, opts, stream)$
        #fitSigmoid(out, x, y, w, opts, stream)$
        #fitIsotonic(out, x, y, w, opts)$
        #fitMinimum(out, x, y, opts)$
        #logitInverse(b0, b1, pCrit)$
        #sigmoidInverse(A, B, c, d, yCrit)$
        #ciLogistic(b, covB, opts, stream)$
        #ciSigmoid(p, covP, opts, stream)$
        #percentileCI(th, alpha)$
        #percentile(x, p)$
        #randn2(m, n, stream)$
    }

    Threshold ..> PermTest : detect() calls run()
    Threshold ..> Artifacts : windowRows
    Session ..> Threshold : detect / estimateThresholds
    Plot ..> Threshold : detection() draws a fit output
```

How `estimate` chooses the model and the data it fits:

```mermaid
flowchart LR
    D["detect() per level"] --> E{"estimate()<br/>FitTarget"}
    E -->|"binary"| B["isSig 0/1"]
    E -->|"p"| P["1 - p"]
    E -->|"strength"| S["max-statistic"]
    B --> F["fit(Type)"]
    P --> F
    S --> F
    F -->|"GLM slope not positive"| I["isotonic"]
    F -->|"any fit throws"| M["minimum"]
```

## Two halves, one unit each

| Half | Unit | Returns |
|---|---|---|
| `detect(X, ...)` | **One condition**: is there a time-locked response in this `[nSamples x nSweeps]` matrix? | p-value, detection strength, verdict |
| `fit(x, y, ...)` / `estimate(levels, det, ...)` | **One series**: level against detection | The level at which the criterion is met, a confidence interval, and a curve to draw |

Neither half loops over conditions, frequencies or sessions. Assembling a series is the
caller's job. `mabr.analysis.Session.estimateThresholds` assembles one for each group of
a session's conditions, and a study is your own loop over sessions.

Nothing here needs the Statistics or Curve Fitting toolboxes, which `mabr.Config`
deliberately does not require:

| Instead of | This class uses |
|---|---|
| `fitglm` | Iteratively reweighted least squares (`logisticIRLS`) |
| Curve Fitting's `fit` | `fminsearch` (`sigmoidFit`), from several starts |
| Parametric CI from a toolbox | Monte Carlo draws from a covariance taken from the fit's own Jacobian, with a linear-interpolation percentile |
| `quantile` | A local `percentile` |

## What `Criterion` means

> 🔑 **`Criterion` means two different things, and `FitTarget` decides which.** The
> model does not.

| `FitTarget` | `Criterion = 0.5` is... |
|---|---|
| `"binary"` (the `isSig` verdicts) | a **probability**: the level at which a response becomes detectable half the time. This is what "ABR threshold" normally means |
| `"strength"` (the graded max-statistic) | a **fraction of the response range**: the half-maximum of the growth function. On real data this sits well above the detection threshold, because the response keeps growing after it first appears |
| `"p"` (`1 - p`) | a probability to `glm`. To the other models it is a fraction of the observed (or fitted) range of `1 - p` |

Both readings are useful. Reading one as the other is how a threshold gets misreported.
`estimate`'s `"auto"` gives each model the target it is a model of: `binary` for `glm`
and `minimum`, `strength` for `sigmoid` and `isotonic`. Ask for `FitTarget="binary"`
explicitly when you want a detection threshold out of a sigmoid or isotonic fit.
`verify_analysis` Part G asserts the two readings separately, so they cannot quietly
merge.

## The four models

| `Type` | Model | Assumes | CI |
|---|---|---|---|
| `"glm"` (default) | Binomial logistic regression by IRLS. The psychometric reading | A logistic psychometric function | Monte Carlo from `N(b, covB)` |
| `"sigmoid"` | `y = A + (B-A)/(1+exp(-(x-c)/d))`, fitted by `fminsearch` | Sigmoidal growth. Uses more of the evidence than a 0/1 collapse | Monte Carlo through the Jacobian covariance |
| `"isotonic"` | Pooled-adjacent-violators monotone fit | Only that detection does not get worse with level. The safe choice for a noisy or short series | None |
| `"minimum"` | The lowest level whose value reaches the criterion | Nothing. Entirely determined by the level spacing, which is why it is a fallback rather than a default | None |

### Why the sigmoid's asymptotes are pinned

`Asymptotes = "fixed"` (the default) takes `A` and `B` from the observed range and fits
only the midpoint `c` and the slope `d`. `"fit"` estimates all four.

Four free parameters on the six or eight levels a real series holds is too many whenever
the response is still growing at the loudest level, which is the usual case. The fit
then invents a ceiling far above anything measured and moves the midpoint out with it.
On the verification's own data, this produced 184 dB before it was fixed. With the
asymptotes pinned, `Criterion` means a fraction of the response range that was actually
observed. The slope is fitted through its logarithm so the curve cannot fit backwards.

## Static methods

| Method | What it does |
|---|---|
| `d = detect(X, Name=Value)` | Windows `X` to `Rows`, then runs `PermTest.run`. Returns `d.p` (clamped to `[0 1]`), `d.isSig` (`p < Alpha`), `d.strength` (the observed max-statistic), `d.nSweeps` and `d.result` (the full `PermTest` result). Options: `Rows` (`[]`), `Method` (`"clusterMass"`), `NumPermutations` (`1000`), `Alpha` (`0.05`), `MinClusterSize` (`1`), `TFCE`, `Seed` (`[]`) |
| `out = fit(x, y, Name=Value)` | Fits one series. Options: `Type` (`"glm"`), `Criterion` (`0.5`), `Weights` (`[]` = all ones), `Normalize` (`true`), `Asymptotes` (`"fixed"`), `Extrapolate` (`true`), `NearestLevel` (`false`), `Interpolate` (`false`, isotonic only), `CINumSamples` (`2000`), `CIAlpha` (`0.05`), `Ridge` (`1e-6`), `Seed` (`[]`) |
| `out = estimate(levels, det, Name=Value)` | Fits one series of `detect` results (a struct array, one per level). It chooses `y` from `FitTarget` (`"auto"` / `"binary"` / `"p"` / `"strength"`) and weights by `[det.nSweeps]`, then calls `fit` and adds `out.FitTarget`. Options: `Type`, `FitTarget`, `Criterion`, `Asymptotes`, `Extrapolate`, `NearestLevel`, `CIAlpha`, `CINumSamples`, `Seed` |
| `[b,covB,converged] = logisticIRLS(x, y, w, ridge)` | Weighted logistic regression. `b = [intercept; slope]`. Fractional `y` is handled as a binomial proportion. `covB` is `NaN(2)` when ill-conditioned |
| `[p,resid,J,converged] = sigmoidFit(x, y, w, asymptotes)` | The sigmoid fit. `p` is always reported as `[A; B; c; log(d)]`, whichever branch ran. `J` is the finite-difference Jacobian, whose pinned columns are zero |
| `iso = isotonicPAV(x, y, w)` | Weighted pooled-adjacent-violators fit with repeated `x` collapsed first. Returns `.x`, `.y`, `.w` and `.yhat` |

## The fit output struct

| Field | Content |
|---|---|
| `Threshold` | The estimate, or `Inf` when the criterion is never met |
| `CI` | `[lower upper]`, or `[NaN NaN]` when unavailable |
| `Type` | The model **actually used**. This can differ from the one requested when a fallback ran |
| `FitTarget` | Set by `estimate` only |
| `Criterion` | As given |
| `Predict` | `@(x)` the fitted curve, for drawing |
| `Model` | The fitted parameters: `b`/`cov` (glm), `A`/`B`/`c`/`d`/`p`/`asymptotes` (sigmoid), the PAV struct (isotonic), or `x`/`y` (minimum) |
| `X` / `Y` | The inputs |
| `Scale` | `[lo hi]` when `y` was rescaled to `[0 1]`, else `[0 1]` |
| `Converged` | `true` when the fit converged |
| `Message` | Why a fallback ran, or `""` |

## Contract

- **An unreached threshold is `Inf`, never a made-up number.** It means "no response at
  any level presented", which is a finding. What to plot for it (usually
  `max(level) + step`) is the caller's decision.
- **Fallbacks are said out loud.** A GLM whose slope is not positive falls back to
  `isotonic`, since a flat or falling psychometric function is not a threshold. Any fit
  that throws falls back to `minimum`, including a sigmoid that fails to converge
  (`mabr:analysis:Threshold:sigmoidFailed`, which is caught internally). In both cases
  `Type` says which model ran and `Message` says why.
- **`Normalize` puts a strength in arbitrary units onto `[0 1]`** before `Criterion` is
  applied. Binary and probability data are already in that range and are left alone.
- **Clamp first, then pin.** `Extrapolate = false` clamps the estimate and the CI into
  the tested range. `NearestLevel = true` then moves it to the **first tested level at or
  above** the estimate. That is a ceiling rather than a nearest-neighbour round.
- **Fewer than two usable levels** returns `Threshold = Inf` with a `Message`.
  Non-finite `x`, `y` or weights are dropped first.
- **`Seed`** feeds a private `RandStream('threefry')` for the Monte Carlo CI draws.
  Leaving it as `[]` uses the global `rng`.

## Usage

```matlab
% one series by hand
for k = 1:numel(levels)
    d(k) = mabr.analysis.Threshold.detect(S{k,1}, Rows=rows, Method="tfce", Seed=1); %#ok<SAGROW>
end
f = mabr.analysis.Threshold.estimate(levels, d, Type="glm", FitTarget="binary");
f.Threshold, f.CI
mabr.analysis.Plot.detection(f);

% a growth-function half-maximum from the same detections
g = mabr.analysis.Threshold.estimate(levels, d, Type="sigmoid");   % auto -> strength

% or on plain numbers
f = mabr.analysis.Threshold.fit(levels, double([d.isSig]), Type="isotonic");
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: thresholds in the pipeline
- [[mabr.analysis.PermTest|mabr.analysis.PermTest-Class-Reference]]: the test behind `detect`
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]]: `estimateThresholds`, `setThreshold`, the `Thresholds` table
- [[mabr.analysis.Plot|mabr.analysis.Plot-Class-Reference]]: `detection`, `audiogram`
