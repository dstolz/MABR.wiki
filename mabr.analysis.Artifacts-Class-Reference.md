# `mabr.analysis.Artifacts` Class Reference

Per-sweep artifact detection for **one** condition. It returns a flag per sweep and never
removes a sweep:
[+mabr/+analysis/Artifacts.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/Artifacts.m).

Read [[Offline Analysis Classes]] first. This page covers the class member by member.

## Table of contents

- [Class diagram](#class-diagram)
- [Relative or absolute: two different questions](#relative-or-absolute-two-different-questions)
- [Constant properties](#constant-properties)
- [Static methods](#static-methods)
- [Contract](#contract)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member. The class holds no state: every member is a constant or a
static method.

```mermaid
classDiagram
    class Artifacts {
        <<static only>>
        +Features$
        +Methods$
        +detect(X, opts)$
        +feature(X, name, rows)$
        +windowRows(X, rows)$
        +windowMask(t, win)$
        +plotDiagnostic(X, isArt, info, opts)$
    }

    Session ..> Artifacts : reject() per condition
    Session ..> Artifacts : windowMask for every ms window
    Threshold ..> Artifacts : windowRows, response window
    Artifacts ..> Plot : plainAxes
```

## Relative or absolute: two different questions

Every method judges one `[nSamples x nSweeps]` matrix and returns a logical vector. What
to do with the verdict is left to the caller. `mabr.analysis.Session` keeps the samples
and leaves flagged sweeps out of every average, which is the same rule the acquisition
side follows in `mabr.data.Recording.IsArtifact`.

The two families of criterion answer different questions:

| Family | `Method` | Flags a sweep that... | Strength | Weakness |
|---|---|---|---|---|
| **Relative** | `"median"`, `"mean"`, `"quartiles"`, `"grubbs"`, `"gesd"`, `"movmedian"`, `"movmean"` | stands out from the **others in the same condition**, judged by `isoutlier` | Adapts to each electrode and each animal. This is what the offline pipeline has always done | Always finds something, even in clean data, and cannot flag a condition that is uniformly bad |
| **Absolute** | `"threshold"` | has a feature above a fixed number | Can be decided for one sweep on its own, is comparable across a session, and **can** condemn a whole condition | Needs a number that suits the electrode chain |
| — | `"none"` | nothing | — | — |

The absolute criterion is the offline counterpart of what
[[mabr.metrics|mabr.metrics-Class-Reference]]`.detect_artifacts` does live during
acquisition.

The feature is computed **inside a response window** (`Rows`), because a sweep is judged
on the part of it being measured. Baseline drift before the onset is a different defect
from a movement transient on top of wave IV.

## Constant properties

| Property | Value |
|---|---|
| `Features` | `["rms","std","meanabs","peak2peak","posPeak","negPeak","absPeak"]` |
| `Methods` | `["median","mean","quartiles","grubbs","gesd","movmedian","movmean","threshold","none"]` |

## Static methods

| Method | What it does |
|---|---|
| `[isArt,info] = detect(X, Name=Value)` | Flags artifact sweeps in `X` (`[nSamples x nSweeps]`). Options: `Rows` (`[]` = all rows), `Feature` (`"absPeak"`), `Method` (`"median"`), `Threshold` (`Inf`, must be positive), `MethodArgs` (`struct()` of extra `isoutlier` name-value arguments). Returns `isArt` as `1 x nSweeps logical` |
| `f = feature(X, name, rows)` | A pure per-sweep number inside the window: `1 x nSweeps`. `name` defaults to `"absPeak"` |
| `Y = windowRows(X, rows)` | `X(rows,:)`. `rows` may be `[]` (all rows), a logical mask of length `nSamples`, or indices |
| `rows = windowMask(t, win)` | Logical mask for a `[t0 t1]` window over `t`, in the order given or reversed |
| `ax = plotDiagnostic(X, isArt, info, Name=Value)` | Two tiles: a histogram of the feature with the bounds applied, and the surviving mean with the rejected sweeps drawn over it. Options: `Time`, `Parent` (a tiledlayout) |

### Features

| Name | Per sweep |
|---|---|
| `rms` | `sqrt(mean(Y.^2))` |
| `std` | `std(Y,0,1)` |
| `meanabs` | `mean(abs(Y))` |
| `peak2peak` | `max - min` |
| `posPeak` | `max` |
| `negPeak` | `min` (signed) |
| `absPeak` | `max(abs(Y))` |

### The `info` struct

| Field | Content |
|---|---|
| `feature` | The per-sweep values actually judged |
| `lower` / `upper` | The bounds that were applied. For `"threshold"` these are `∓Threshold`; for relative methods they come from `isoutlier` |
| `method` / `name` | The `Method` and `Feature` used |
| `count` | Number of sweeps flagged |

## Contract

- **`windowMask` is the only place a millisecond window becomes a mask.** `Session` uses
  it for rejection, detection, `sweeps(Window=...)` and `ResponseRows`, so a rejection
  window and a plot window cannot round differently.
- **Empty `rows` means all rows.** That is the only reading that cannot silently drop
  data.
- **`"threshold"` judges a signed feature by its magnitude.** `negPeak` is compared as
  `abs(f) > Threshold`. Every other feature is already non-negative.
- **An empty `X` returns `false(1,0)`** without error.
- **Errors:**

| Identifier | Raised when |
|---|---|
| `mabr:analysis:Artifacts:noThreshold` | `Method="threshold"` is used without a finite `Threshold` |
| `mabr:analysis:Artifacts:rowMismatch` | A logical `Rows` mask is not `nSamples` long |
| `mabr:analysis:Artifacts:emptyWindow` | `Rows` selects no samples |

## Usage

```matlab
rows  = mabr.analysis.Artifacts.windowMask(t_ms, [0 10]);

isArt = mabr.analysis.Artifacts.detect(X, Rows=rows);                         % relative
[isArt,info] = mabr.analysis.Artifacts.detect(X, Rows=rows, ...
    Method="threshold", Feature="absPeak", Threshold=50e-6);                  % absolute
mabr.analysis.Artifacts.plotDiagnostic(X, isArt, info, Time=t_ms);

% or across a whole session
s.reject(Method="median", Feature="absPeak");
s.reject(Method="threshold", Threshold=100e-6);    % Keep=true: adds to the flags above
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: rejection in the pipeline
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]]: `reject`, `clearRejected`, `HonorAcquisitionArtifacts`
- [[mabr.metrics|mabr.metrics-Class-Reference]]: `detect_artifacts`, the live, fixed-threshold criterion
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]]: the acquisition-time policy
- [[mabr.data.Recording|mabr.data.Recording-Class-Reference]]: `IsArtifact`, the same flag-not-delete rule
