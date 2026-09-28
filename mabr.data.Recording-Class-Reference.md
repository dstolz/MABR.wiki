# `mabr.data.Recording` Class Reference

Member-by-member reference for one acquired channel and everything derived from it:
[+mabr/+data/Recording.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bdata/Recording.m).

For what reaches disk, read [[Data Model and File Formats]].

## Table of contents

- [Class diagram](#class-diagram)
- [Three rules that explain the whole class](#three-rules-that-explain-the-whole-class)
- [The filtered-trace cache](#the-filtered-trace-cache)
- [Properties](#properties)
- [Dependent properties](#dependent-properties)
- [Methods](#methods)
- [The artifact index problem](#the-artifact-index-problem)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`#` marks a private member; `<<value>>` a value class, so every method that changes it
returns the changed copy.

```mermaid
classDiagram
    class Recording {
        <<value>>
        +SampleRate = 1
        +Data
        +SweepOnsets
        +SweepLength = 1
        +SweepValue
        +IsArtifact
        +DecimationFactor = 1
        +DetrendPoly = -1
        +SmoothSpan = 0
        +Filters = mabr.FilterPolicy
        +FFTOptions
        #Processed
        +N
        +SweepDuration
        +TimeVector
        +ProcessedData
        +ValidSweeps
        +SweepData
        +CleanSweeps
        +CleanSweepData
        +NumSweeps
        +NumCleanSweeps
        +NumArtifacts
        +SweepMean
        +noisePower
        +signalPower
        +RMS
        +SNR
        +Recording(Fs, Data, SweepOnsets, SweepLength, DecimationFactor)
        +designFilters()
        +withProcessed(x, policy)
        +applyFilter(x)
        +fft()
        +to_struct()
        #sweep_index()
    }

    class FilterPolicy {
        <<value>>
        +design(Fs)
        +apply(x)
        +sameSettings(other)
    }

    Recording *-- FilterPolicy : Filters
    Block *-- Recording : ADC, Timing
    io ..> Recording : writes Data, decimated
    Pipeline ..> Recording : finalize supplies the filtered trace
    AcqController ..> Recording : assemble_blocks builds and judges

    note for Recording "Cycle-free: no back-reference to a parent, unlike the legacy abr.Buffer"
```

The derivation chain — everything descriptive hangs off `CleanSweepData`:

```mermaid
flowchart TB
    D["Data — raw, never modified"] --> PD["ProcessedData<br/>cached Processed, else Filters.apply(Data)"]
    PD --> SD["SweepData<br/>windows at ValidSweeps"]
    SD --> CS["CleanSweepData<br/>artifact columns dropped"]
    CS --> M[SweepMean]
    CS --> NP[noisePower]
    M --> SP[signalPower]
    CS --> R[RMS]
    NP --> S[SNR]
    SP --> S
    D --> IO[".abr file — the RAW trace"]
```

## Three rules that explain the whole class

1. **It is cycle-free.** Unlike the `abr.Buffer` it replaces, it holds **no**
   back-reference to a parent object — the old `ABRobj` handle cycle that `to_struct`
   had to strip. The decimation factor is passed explicitly instead.

2. **Filtering is explicit and opt-in.** `Data` is never filtered in place, and
   `mabr.data.io` saves `Data`, so **a `.abr` file always carries the raw trace**.
   Before `designFilters()` (or `withProcessed`) is called, `ProcessedData` returns raw
   `Data`. This resolves the legacy ambiguity where a bandpass/notch was designed in the
   live path but never applied.

3. **Artifacts are marked, never removed.** Flagged samples stay in `Data` and reach the
   file untouched; what changes is that everything *descriptive* is computed from
   `CleanSweepData`. Use `SweepData` when you want every sweep regardless of verdict.

## The filtered-trace cache

`ProcessedData` is what every descriptive accessor starts from — `SweepData`,
`CleanSweepData`, `NumSweeps`, `SweepMean`, `noisePower`, `SNR`, `RMS`. Without a cache
each of them ran `filtfilt` over the whole trace again: one finalized block cost five or six
passes between finalization, `Block.computeMetrics`, and the viewers that took it.

So the filtered trace is kept in the private `Processed` property:

| Event | Effect on `Processed` |
|---|---|
| `designFilters()` | Designs the chain at `SampleRate`, then **fills** the cache with `Filters.apply(Data)` — the one place the whole trace is filtered here |
| `withProcessed(x,policy)` | Adopts a trace filtered **elsewhere** (by `mabr.compute.Pipeline.finalize`, in whichever process ran it) as the cache |
| `set.Data` | **Clears** it |
| `set.Filters` | **Clears** it |
| setting `IsArtifact`, `SweepOnsets`, … | No effect — the trace and the chain are unchanged |

Because assigning `Filters` clears the cache, the order inside `designFilters` — design,
then fill — is the order that matters. The cache is **not** part of `to_struct`: `io`
writes `Data`, and a cache is a consequence, not data.

`withProcessed` checks before it trusts: `policy` is the chain that produced `x`, and if it
does not ask for the same sections and corners as this Recording's `Filters`
(`FilterPolicy.sameSettings`), `x` describes a chain the Recording does not hold — so the
trace is simply filtered here after all (`designFilters`), which is slower and right rather
than fast and wrong. Either way the Filters end up designed, so a Recording that took this
route is indistinguishable from one that called `designFilters()`. A length mismatch is an
error, `mabr:data:Recording:processedSize`.

> 💡 With the cache empty, `ProcessedData` computes `Filters.apply(Data)` on each access.
> That is the raw trace for an undesigned policy (`apply` is a pass-through then), which is
> the opt-in rule above — but if you assign an **already designed** policy to `Filters`
> and never call `designFilters()`, every access filters again. Call `designFilters()`.

## Properties

| Property | Type / default | Meaning |
|---|---|---|
| `SampleRate` | `(1,1) double`, `1` Hz | The rate `Data` is stored at. Positive, finite |
| `Data` | `(:,1) single` | The samples. **Never filtered in place**; assigning it clears the cache |
| `SweepOnsets` | `(:,1) double` | Indices into `Data`, non-negative integers |
| `SweepLength` | `(1,1) double`, `1` | Sweep window, in samples. Positive integer |
| `SweepValue` | `[]` | Free-form per-sweep value (unused by the core path) |
| `IsArtifact` | `(:,1) logical`, `false(0,1)` | Aligned with **`SweepOnsets`** — see [below](#the-artifact-index-problem) |
| `DecimationFactor` | `(1,1) double`, `1` | DAC/ADC ratio, so `io` can decimate at save time |
| `DetrendPoly` | `(1,1) double`, `-1` | Detrend applied to `SweepMean`: `-1` off, `0` remove the mean, `1`–`9` polynomial order |
| `SmoothSpan` | `(1,1) double`, `0` | `movmean` span applied to `SweepMean`; `0` = off |
| `Filters` | `(1,1) mabr.FilterPolicy` | The display chain — the **same object** the GUI edits and the live view applies. Assigning it clears the cache |
| `FFTOptions` | `struct` | `windowFcn` (`@flattop`), `inDecibels` (`true`) |

### Private

| Property | Meaning |
|---|---|
| `Processed` | `(:,1) single` — the cached filtered trace; see [above](#the-filtered-trace-cache) |

**Rate/decimation convention:** `Data` is stored at its acquisition `SampleRate`;
`DecimationFactor` records the ratio so `mabr.data.io` can `resample(Data,1,df)` and
`round(SweepOnsets/df)` at save time — exactly what the legacy `save_abr_data` did.
`AcqController` builds its Recordings at the ADC rate with a factor of `1`, since the
pipeline has already resampled.

## Dependent properties

| Property | Meaning |
|---|---|
| `N` | `numel(Data)` |
| `SweepDuration` | `SweepLength / SampleRate` (s) |
| `TimeVector` | `(0:SweepLength-1)'/SampleRate` — starts **at the onset**, which is why `TraceInspector`'s search windows are "ms re stimulus onset" with no offset |
| `ProcessedData` | The cached filtered trace, or `Filters.apply(Data)` when there is none |
| `ValidSweeps` | Logical per `SweepOnsets`: does the whole window lie inside `Data`? |
| `SweepData` | `[SweepLength × nValid]` from `ProcessedData` — every sweep whose window fits |
| `CleanSweeps` | Logical per **`SweepData` column**: not flagged artifact |
| `CleanSweepData` | `SweepData` with the flagged columns removed |
| `NumSweeps` / `NumCleanSweeps` | Columns of `SweepData` / `CleanSweepData` |
| `NumArtifacts` | `nnz(IsArtifact)` |
| `SweepMean` | Mean of `CleanSweepData` (`omitnan`), then `DetrendPoly`, then `SmoothSpan` |
| `noisePower` | ± averaging over the clean sweeps only: RMS of (mean of odd sweeps − mean of even sweeps) |
| `signalPower` | `rms(SweepMean)` |
| `RMS` | Per-sweep RMS of the clean sweeps — a `1 × NumCleanSweeps` row |
| `SNR` | `20*log10(signalPower / noisePower)`, dB |

> ⚠️ **With every sweep flagged, `SweepMean` is all-NaN.** There is no mean to report,
> and an all-NaN result says so rather than returning a misleading zero. Viewers skip it.

`noisePower` excludes artifacts for the same reason `SweepMean` does: an artifact left in
would be measured as noise it is not.

## Methods

| Method | What it does |
|---|---|
| `Recording(Fs,Data,SweepOnsets,SweepLength,DecimationFactor)` | Construct. All arguments optional; `Data` is stored as a `single` column |
| `designFilters()` | Design the enabled sections **at this Recording's own `SampleRate`** and fill the cache. Value class — reassign |
| `withProcessed(x,policy)` | Adopt `x` as the filtered trace, if `policy` asks for the same chain as `Filters`; otherwise fall back to `designFilters()`. Value class — reassign |
| `applyFilter(x)` | Apply the designed chain zero-phase to a vector, returning `single` |
| `fft()` | `[M,f]` single-sided magnitude spectrum of `SweepMean`, windowed and scaled per `FFTOptions`; empty when fewer than two finite samples |
| `to_struct()` | Plain-struct snapshot: `SampleRate`, `Data`, `SweepOnsets`, `SweepLength`, `SweepValue`, `IsArtifact`, `DecimationFactor` |

### Why `designFilters` builds IIR, not FIR

An FIR of any practical order **cannot** realize a 10 Hz corner at a 12 kHz sample rate.
The previous order-10 `bandpassfir`/`bandstopfir` pair measured **0.0 dB at both DC and
60 Hz** — it removed neither baseline drift nor line noise. Butterworth IIR designs do
the job, and because `FilterPolicy.apply` runs them through `filtfilt`, the response is
zero-phase: the phase distortion that normally motivates FIR here does not apply.

## The artifact index problem

`IsArtifact` is indexed by **`SweepOnsets`**. `SweepData` is indexed by the **subset whose
window fits inside `Data`**. Those are not the same list: a run cut short leaves the last
onset's window running off the end, and that sweep is absent from `SweepData`.

So anything per-sweep must map through `ValidSweeps`:

```mermaid
flowchart LR
    A["IsArtifact<br/>one per SweepOnsets"] -->|"IsArtifact(ValidSweeps)"| B["CleanSweeps<br/>one per SweepData column"]
    B --> C["CleanSweepData"]
```

`CleanSweeps` does exactly that mapping, once, so `SweepMean`, `SNR`, and
`Block.computeMetrics` cannot disagree about which sweeps count. An `IsArtifact` whose
length does not match `SweepOnsets` is ignored — every valid sweep counts as clean.

> 🔑 **`ADC.IsArtifact` is written to the `.abr` file** alongside `ADC.SweepPolarity`, so
> offline analysis can override the call — or ignore it and use
> `abr_analysis/rejectArtifacts`, which rejects by `isoutlier` across a whole session
> instead. A fixed threshold is what the *live* path needs, because it has to be decidable
> for one sweep as it arrives.

## Usage

```matlab
rec = mabr.data.Recording(12000, data, onsets, 120);

rec.Filters = mabr.FilterPolicy;      % 10–3000 Hz + 60 Hz notch
rec = rec.designFilters();            % value class — reassign; fills the cache

fprintf('%d sweeps, %d rejected, SNR %.1f dB\n', ...
    rec.NumSweeps, rec.NumArtifacts, rec.SNR);

plot(rec.TimeVector*1e3, rec.SweepMean*1e6);
xlabel('ms re onset'); ylabel('\muV')
```

Adopting a trace filtered in another process, as `AcqController.assemble_blocks` does:

```matlab
rec = mabr.data.Recording(adcFs, p.Data, p.Onsets, p.SweepLength, 1);
rec.Filters    = filters;                        % clears any cache
rec            = rec.withProcessed(p.Processed, madeWith);
rec.IsArtifact = p.Flags;                        % leaves the cache alone
```

Every sweep, verdict included:

```matlab
all   = rec.SweepData;                    % [SweepLength x nValid]
kept  = rec.CleanSweepData;               % artifact columns dropped
flags = rec.IsArtifact(rec.ValidSweeps);  % aligned with `all`
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.data.Block|mabr.data.Block-Class-Reference]] — what holds one of these
- [[mabr.data.io|mabr.data.io-Class-Reference]] — the save-time decimation and the `.abr` fields
- [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]] — the chain in `Filters`
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — where the trace `withProcessed` adopts comes from
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]] — what sets `IsArtifact`
- [[Compute Workers]], [[Data Model and File Formats]], [[Analyzing Your Data]]
