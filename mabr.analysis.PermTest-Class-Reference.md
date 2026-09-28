# `mabr.analysis.PermTest` Class Reference

A sign-flip permutation test for **one** ABR condition: are these sweeps time-locked to
anything, or are they noise?
[+mabr/+analysis/PermTest.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/PermTest.m).

Read [[Offline Analysis Classes]] first. This page covers the class member by member.

## Table of contents

- [Class diagram](#class-diagram)
- [The test](#the-test)
- [Vectorized permutations](#vectorized-permutations)
- [Static methods](#static-methods)
- [The result struct](#the-result-struct)
- [Contract](#contract)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member and `#` a private one. The class holds no state.

```mermaid
classDiagram
    class PermTest {
        <<static only>>
        +run(X, opts)$
        +tFromSums(sumX, sumSq, n)$
        +maxClusterMass(T, thr, minSz)$
        +tfce(T, par, minSz)$
        +fwerP(stat, null)$
        +plot(result, ax)$
        #maxPositiveMass(T, thr, minSz)$
        #tfceOneSided(X, E, H, dh, minSz)$
        #clusterTable(t, thr, minSz, null)$
        #getdef(s, f, d)$
    }

    Threshold ..> PermTest : detect() calls run()
    PermTest ..> t_quantile : cluster t threshold
    PermTest ..> Plot : plainAxes
```

## The test

The null distribution is built by flipping the sign of **whole sweeps** at random (a
Rademacher permutation). That is the right null for a one-sample test of a signal
averaged across sweeps: if nothing is time-locked, a sweep and its negative are equally
likely.

The family-wise error over samples is controlled by a **max-statistic** null. Each
permutation contributes only its largest statistic across the window, so the global
p-value needs no further correction for the number of samples. All three statistics are
two-sided:

| `Method` | Statistic | Sensitive to | Free parameter |
|---|---|---|---|
| `"clusterMass"` (default) | Largest summed-t run above the t threshold | Sustained deflections | The t threshold (from `Alpha`) and `MinClusterSize` |
| `"tmax"` | Largest `abs(t)` anywhere | Sharp peaks. This is the strictest | None |
| `"tfce"` | Threshold-free cluster enhancement (Mensen & Khatami, 2013), which integrates extent against height | Usually the most sensitive on ABR data | `TFCE` exponents `E` and `H`, and step `dh` |

The observed t map is the analytic one-sample t across sweeps. The t threshold is
`mabr.metrics.t_quantile(1 - Alpha/2, n - 1)`, so no Statistics toolbox is needed.

## Vectorized permutations

This is what makes the class practical. A sign flip changes `sum(X)` but leaves
`sum(X.^2)` untouched, so a whole block of permuted t-maps is **one matrix product**,
`X * flips`, followed by elementwise arithmetic (`tFromSums`). The cluster and TFCE
statistics are then computed for the whole block at once by run-length arithmetic,
rather than sample by sample:

- **Cluster mass** takes run boundaries from one `diff` of the supra-threshold mask. Each
  run's mass is the difference of a running sum (`cumsum`) at its two ends.
- **TFCE** adds `extent^E * h^H * dh` to every sample of a supra-`h` run using a
  difference array: two writes per run and one `cumsum`, rather than a loop over the
  run's samples.

`verify_analysis` Part E holds both statistics against a naive per-row implementation.

## Static methods

| Method | What it does |
|---|---|
| `[pVal,result] = run(X, Name=Value)` | Tests one `[nSamples x nSweeps]` matrix. Options: `Method` (`"clusterMass"`), `NumPermutations` (`1000`), `Alpha` (`0.05`, two-sided per sample), `MinClusterSize` (`1`), `TFCE` (`struct('E',0.5,'H',2.0,'dh',0.1)`), `Seed` (`[]` = the global `rng`), `BlockSize` (`512` permutations per batch) |
| `t = tFromSums(sumX, sumSq, n)` | One-sample t from the sufficient statistics, computed elementwise. Non-finite values become `0` |
| `m = maxClusterMass(T, thr, minSz)` | Largest absolute cluster mass per row of `T` (`[nRows x nSamples]`), taking the larger of the positive and negative runs |
| `A = tfce(T, par, minSz)` | Two-sided TFCE map, the same size as `T`. The larger of the positive and negative enhancements at each sample |
| `p = fwerP(stat, null)` | FWER-corrected p per sample against a max-statistic null, `(1 + count(null >= stat)) / (nPerm + 1)` |
| `ax = plot(result, ax)` | Two tiles: the t map against `±tThresh` with significant samples marked, and the permutation null with the observed statistic |

## The result struct

| Field | Content |
|---|---|
| `method` | The statistic used |
| `t` | `1 x nSamples` observed t map |
| `tThresh` | The two-sided t threshold |
| `statistic` | Observed max-statistic |
| `null` | `[nPerm x 1]` max-statistic null |
| `pSample` | FWER-corrected p per sample, for **every** method |
| `sigMask` | `pSample < Alpha` |
| `nSweeps` / `nSamples` | Input size |
| `alpha` | `Alpha` as given |
| `clusters` | `clusterMass` only: a struct array with `.sign`, `.first`, `.last`, `.mass` and `.p`, one element per observed cluster, each with a p-value from the same null |

## Contract

- **The global p uses the +1 correction**, `(1 + count(null >= observed)) / (nPerm + 1)`,
  so a p of exactly zero cannot occur. No finite number of permutations could justify
  one.
- **Fewer than two sweeps returns `pVal = NaN`** and an otherwise empty result. There is
  no spread to test.
- **`Seed` makes a run reproducible.** It creates a private `RandStream('threefry')`, so
  the global `rng` is left alone. This matters more than it looks: a threshold is fitted
  to these p-values, so an unseeded test makes the threshold itself jitter between
  re-analyses of the same data. `mabr.analysis.Session.detect` seeds with `1` by default.
  Called directly, this class does not seed.
- **The orientation is `[nSamples x nSweeps]`**, like everything else in
  `+mabr/+analysis`. The legacy `permtest` took the transpose, so every call site had to
  transpose.

## Usage

```matlab
[p,res] = mabr.analysis.PermTest.run(X);                          % X: [nSamples x nSweeps]
[p,res] = mabr.analysis.PermTest.run(X, Method="tfce", ...
                                     NumPermutations=2000, Seed=1);
mabr.analysis.PermTest.plot(res);

% or through the detection wrapper, which windows first and returns a verdict
d = mabr.analysis.Threshold.detect(X, Rows=rows, Method="tfce", Seed=1);
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: detection in the pipeline
- [[mabr.analysis.Threshold|mabr.analysis.Threshold-Class-Reference]]: `detect`, the wrapper that turns a test into a verdict
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]]: `detect()` across every condition
- [[mabr.metrics|mabr.metrics-Class-Reference]]: `t_quantile`
- Mensen, A., & Khatami, R. (2013). Advanced EEG analysis using threshold-free cluster-enhancement and non-parametric statistics. *NeuroImage*, 67, 111–118.
