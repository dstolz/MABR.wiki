# `mabr.analysis.Filter` Class Reference

The zero-phase FIR band used for offline reprocessing. It is designed once per session
and applied to each whole continuous trace:
[+mabr/+analysis/Filter.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/Filter.m).

Read [[Offline Analysis Classes]] first. This page covers the class member by member.

## Table of contents

- [Class diagram](#class-diagram)
- [Not the display filter](#not-the-display-filter)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Behaviour worth knowing](#behaviour-worth-knowing)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member and `#` a private one. The defaults shown are the default band.

```mermaid
classDiagram
    class Filter {
        <<value>>
        +HighPass = [150 300]
        +LowPass = [3000 4200]
        +PassRipple = 0.01439
        +StopRipple = 0.03162
        +Density = 20
        +Method = filtfilt
        +SampleRate
        +HighNum
        +HighDen = 1
        +LowNum
        +LowDen = 1
        +Custom = false
        +Designed = false
        +IsDesigned
        +Order
        +MinLength
        +Filter(varargin)
        +design(Fs)
        +apply(x)
        +fits(n)
        +response(n)
        +plotResponse(ax)
        +describe()
        #run(x, b, a)
        +fromCoefficients(hpNum, lpNum, opts)$
        +fromObject(hp, lp, opts)$
        +coefficientsOf(hd)$
        +checkNyquist(edges, nyq, name)$
    }

    Session *-- Filter : Filter property, designed at SampleRate
    Filter ..> Plot : plainAxes
```

Two independent sections, applied in order:

```mermaid
flowchart LR
    X["whole trace"] --> HP["High pass<br/>equiripple FIR<br/>stop 150 / pass 300 Hz"]
    HP --> LP["Low pass<br/>equiripple FIR<br/>pass 3000 / stop 4200 Hz"]
    LP --> Y["filtfilt: zero phase<br/>realized |H|²"]
```

## Not the display filter

This class and [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]] do different jobs,
and they differ on purpose:

| | `mabr.analysis.Filter` | `mabr.FilterPolicy` |
|---|---|---|
| Used by | Offline analysis (`mabr.analysis.Session`) | Live view, metrics, `Recording.ProcessedData` |
| Design | Equiripple FIR (`firpmord` / `firpm`) | Butterworth IIR + notch |
| Default band | 300–3000 Hz passband | 10–3000 Hz, 60 Hz notch |
| Applied to | The whole continuous trace, **before** segmentation | Sweeps and traces on their way to a plot |
| Undesigned `apply` | **Throws** `notDesigned` | Returns the input unchanged |

Both follow the same idiom. Each is a value object that caches its design: `design(Fs)`
returns a copy carrying the coefficients, and `apply(x)` runs them. Designing is the
expensive half, and a session has one sample rate, so the design happens once per session
rather than once per file.

The reason to filter the continuous trace rather than the sweeps: a sweep is a few
hundred samples, so the filter's edge transient would land on the response. The
continuous trace has an edge only at its two ends.

## Properties

### Public

| Property | Default | Meaning |
|---|---|---|
| `HighPass` | `[150 300]` Hz | `[Fstop Fpass]` for the high pass. Empty disables it |
| `LowPass` | `[3000 4200]` Hz | `[Fpass Fstop]` for the low pass. Empty disables it |
| `PassRipple` | `0.014390163418` | Linear passband tolerance, i.e. 0.25 dB peak to peak |
| `StopRipple` | `0.031622776602` | Linear stopband tolerance, i.e. 30 dB attenuation |
| `Density` | `20` | `firpm` grid density factor |
| `Method` | `"filtfilt"` | `"filtfilt"` (zero phase, which is what a latency measurement needs) or `"filter"` (causal, one pass) |

The edges in each band are sorted before design, so their order does not matter.

### `SetAccess = private`, written by `design` or the static builders

| Property | Default | Meaning |
|---|---|---|
| `SampleRate` | `NaN` | The rate the cached design is for |
| `HighNum` / `HighDen` | `[]` / `1` | High-pass coefficients |
| `LowNum` / `LowDen` | `[]` / `1` | Low-pass coefficients |
| `Custom` | `false` | `true` when the coefficients were supplied from outside rather than designed here |
| `Designed` | `false` | `design(Fs)` has been called |

### Dependent

| Property | Value |
|---|---|
| `IsDesigned` | `Designed && isfinite(SampleRate)` |
| `Order` | Longest coefficient vector minus 1 |
| `MinLength` | The shortest signal `apply` will filter: `3*(longest section - 1) + 1` under `filtfilt`, and `1` under `filter` or with both bands off |

## Methods

| Method | What it does |
|---|---|
| `Filter(Name,Value,...)` | Sets any public property. Returns an **undesigned** filter |
| `obj = design(Fs)` | Designs both enabled sections at `Fs` and caches them. **Value class, so reassign the result.** For a `Custom` filter this only stamps `SampleRate = Fs` |
| `y = apply(x)` | Runs the chain over the columns of `x` and returns `double` |
| `tf = fits(n)` | Is a signal of `n` samples long enough to be filtered? (`true` for an undesigned filter) |
| `[f,mag] = response(n)` | Magnitude of the chain **as applied**, in dB, over `n` points (default `4096`) from 0 to Nyquist. Under `filtfilt` this is `\|H\|²` |
| `ax = plotResponse(ax)` | Draws `response()` on a log-frequency axis with a −6 dB reference line |
| `s = describe()` | For example `"300-3000 Hz FIR (filtfilt, order 214)"`, `"no filtering"`, or `"custom FIR (filtfilt, order N)"` |

> ⚠️ **Under `filtfilt`, a −3 dB design corner reads −6 dB in `response()`.** The data
> passed through the filter twice, so `|H|²` is the honest description of what it saw.
> The class reports that rather than the single-pass design.

## Static methods

| Method | What it does |
|---|---|
| `fromCoefficients(hpNum, lpNum, Name=Value)` | Builds a `Custom` filter from numerators designed elsewhere. Options: `HighDen` (`1`), `LowDen` (`1`), `SampleRate` (`NaN`), `Method` (`"filtfilt"`). `HighPass` and `LowPass` are left empty, because the band edges of a supplied design are unknown |
| `fromObject(hp, lp, Name=Value)` | The same, from `dfilt.*` / `dsp.*` objects. This is what `extractABRResponses` accepted as `HighpassHd` / `LowpassHd`. Options: `SampleRate`, `Method` |
| `[b,a] = coefficientsOf(hd)` | Extracts `[b,a]` from `[]`, a numeric vector, anything with `Numerator` / `Denominator`, or anything `tf()` accepts |
| `checkNyquist(edges, nyq, name)` | Throws `mabr:analysis:Filter:aboveNyquist` for an edge at or above Nyquist |

## Behaviour worth knowing

- **Both bands off is a legitimate setting.** `HighPass = []` together with
  `LowPass = []` means "reprocess unfiltered". `apply` then passes the trace through
  unchanged rather than refusing, so you can compare it against a filtered pass of the
  same data.
- **A signal too short to filter is returned unfiltered, with a warning**
  (`mabr:analysis:Filter:tooShort`). It does not throw, because one truncated run must not
  stop a whole session from being analysed.
- **`apply` on an undesigned filter throws** (`mabr:analysis:Filter:notDesigned`), unlike
  `mabr.FilterPolicy`. You will not normally see this: `Session.segment` designs the
  filter at `SampleRate` whenever it is undesigned or was designed at another rate.
- **A custom design's rate is not checked.** `design(Fs)` on a `Custom` filter overwrites
  `SampleRate` without comparing it to the rate the coefficients were made for. Supplying
  coefficients designed at the session's rate is the caller's job.
- **Errors:** `mabr:analysis:Filter:notDesigned`, `:aboveNyquist`, `:unsupported`
  (`coefficientsOf` cannot read the object). **Warning:** `mabr:analysis:Filter:tooShort`.

## Usage

```matlab
f = mabr.analysis.Filter;                              % 300-3000 Hz
f = mabr.analysis.Filter(HighPass=[100 200], LowPass=[2000 3000]);
f = f.design(12000);                                   % value class, reassign
y = f.apply(x);                                        % x: [nSamples x nChannels]
disp(f.describe())
f.plotResponse();

f2 = mabr.analysis.Filter(HighPass=[], LowPass=[]);    % reprocess unfiltered

s = mabr.analysis.Session(sessionPath);
s.segment(Filter=mabr.analysis.Filter.fromObject(HdHP,HdLP));   % designed elsewhere
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: where filtering sits in the pipeline
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]]: `Filter` property, `segment`
- [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]]: the display chain the live side uses
- [[Analyzing Your Data]]: the `abr_analysis/` pipeline this reproduces
