# `mabr.analysis.Plot` Class Reference

The figures for offline ABR analysis. Every method is static and takes plain data:
[+mabr/+analysis/Plot.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/Plot.m).

Read [[Offline Analysis Classes]] first. This page covers the class member by member.

## Table of contents

- [Class diagram](#class-diagram)
- [Plain data in, so anything can be drawn](#plain-data-in-so-anything-can-be-drawn)
- [Constant properties](#constant-properties)
- [Static methods](#static-methods)
- [Figures](#figures)
- [Utilities](#utilities)
- [Contract](#contract)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member and `#` a private one. The class holds no state.

```mermaid
classDiagram
    class Plot {
        <<static only>>
        +PaletteNames$
        +grid(S, t, rowVals, colVals, opts)$
        +stack(S, t, rowVals, opts)$
        +audiogram(freqs, thresh, opts)$
        +detection(fitOut, opts)$
        +waveform(X, t, opts)$
        +palette(n, name)$
        +bandHalfWidth(Y, kind, conf)$
        +plainAxes(ax)$
        #gridLimits(M, opts)$
        #peakOr0(v)$
        #scaleBar(ax, fullScale, unit, normalize)$
        #niceNumber(x)$
        #niceTicks(tv)$
        #anchors(name)$
    }

    Session ..> Plot : plotGrid / plotAudiogram / plotStack
    Plot ..> Threshold : detection() reads a fit output
    Plot ..> t_quantile : bandHalfWidth ci
    Filter ..> Plot : plainAxes
    Artifacts ..> Plot : plainAxes
    PermTest ..> Plot : plainAxes
```

## Plain data in, so anything can be drawn

No method takes a Session. Each one takes means, a time vector, and level and frequency
values. That means a figure can be drawn from anything, including results loaded from a
`saveResults` file long after the object that made them is gone, or numbers that never
came from a Session at all. `mabr.analysis.Session.plotGrid`, `plotAudiogram` and
`plotStack` are thin wrappers that assemble that data and call in here.

Plot has no File Exchange dependency: no `colorcet` and no `use_fig`. `palette()`
carries its own perceptually uniform colormaps, so a figure looks the same on a rig as it
does on the analysis machine.

## Constant properties

| Property | Value |
|---|---|
| `PaletteNames` | `["linear","fire","rainbow","blue","gray"]`. `linear` is viridis and `fire` is inferno |

## Static methods

### Figures

| Method | Draws |
|---|---|
| `[ax,tl] = grid(S, t, rowVals, colVals, Name=Value)` | The level × frequency grid of averaged waveforms, one tile per condition. This is the picture a threshold is actually read from |
| `ax = stack(S, t, rowVals, Name=Value)` | One frequency's level series, offset into a single axes |
| `ax = audiogram(freqs, thresh, Name=Value)` | Thresholds against frequency on a log axis |
| `ax = detection(fitOut, Name=Value)` | The evidence behind one threshold: the points that were fitted, the fitted curve, and where the criterion was met |
| `ax = waveform(X, t, Name=Value)` | One condition: the mean, an error band, and optionally the individual sweeps |

### Utilities

| Method | What it does |
|---|---|
| `cm = palette(n, name)` | `n` perceptually ordered colours, as `[n x 3]`. `name` defaults to `"linear"`. The ends of the map are trimmed, because the extremes of a perceptual map are too dark or too light to read as a line on white |
| `hw = bandHalfWidth(Y, kind, conf)` | Error-band half-width over the **columns** of `Y` (`[nSamples x nSweeps]`). `kind` is `"std"`, `"sem"` or `"ci"` (`t_quantile`). Any other value gives zeros |
| `plainAxes(ax)` | Switches off the interactive axes toolbar on an array of axes |

## Figures

### `grid`

`S` is an `[nRows x nCols]` cell array. Each cell is a mean vector or an
`[nSamples x nSweeps]` matrix, which is averaged here. **Row 1 of the layout is the
loudest level**, so the series descends the way an ABR series is read. An empty cell is
drawn as an empty tile, which is the honest picture of a condition that was never
collected.

| Option | Default | Meaning |
|---|---|---|
| `Window` | `[-Inf Inf]` ms | Part of `t` to draw |
| `Normalize` | `"column"` | What a tile's full-scale height means: `"column"`, `"global"`, `"tile"` or `"none"` |
| `Colors` / `Palette` | `[]` / `"linear"` | One colour per column |
| `LineWidth` | `1.5` | |
| `RowLabel` / `ColLabel` | `"Level (dB SPL)"` / `"Frequency (kHz)"` | Layout-wide labels |
| `RowFormat` / `ColFormat` | `"%g"` | Tick label formats |
| `Threshold` | `[]` | One level per column. Tints the tile at the first level at or above it and draws a rule along its bottom |
| `Scale` / `Unit` | `1e6` / `"\muV"` | Volts to microvolts, and the scale-bar unit |
| `Parent` | `[]` | A tiledlayout to draw into. Its `GridSize` is set to fit |

The time ruler and a single **scale bar** are drawn on the bottom-left tile only. Every
tile shares the ruler, so copying it into every tile would add clutter and no
information. The scale bar says what a normalized trace is worth.

### `stack`

`S` is an `[n x 1]` cell array with one entry per level, drawn bottom to top. Every
trace shares one scale, so amplitudes stay comparable. Options: `Window`, `Spacing`
(`NaN` = automatic, 2.2 × the peak), `Colors`, `Palette`, `Scale` (`1e6`), `Unit`,
`RowFormat` (`"%g dB"`), `Threshold` (`NaN` = none; draws a dashed line at the first
level at or above it), and `Parent` (an axes).

### `audiogram`

Options: `CI` (`[2 x nFreq]`), `Ceiling` (`NaN` = `max(finite thresholds) + 5`, or `90`
when there are none), `Colors`, `Color` (`[0.1 0.1 0.1]`), `Label` (`true`),
`DisplayName` (`""` = no legend entry), `MarkerSize` (`60`), `Parent`, `Hold` (`false`).
`Palette` is accepted only so the interface matches the other plots. It is not used.

> 🔑 **A threshold of `Inf` is drawn as an open upward triangle at the ceiling, labelled
> `>N`**, not as a number. "Greater than the loudest level presented" is what was
> measured, and plotting it as a value would invite it into an average.

### `detection`

`fitOut` is the struct returned by `mabr.analysis.Threshold.fit` or `.estimate`. The
points are drawn on the scale they were fitted on, which is the scale the criterion was
applied on. When `fitOut.Scale` shows the data were rescaled, the y label gains
`(scaled)`. The threshold is marked with a vertical line, and the CI as a shaded span
when both of its ends are finite. Options: `Parent`, `XLabel` (`"Level (dB SPL)"`),
`YLabel` (`""` = `"Detection"`).

### `waveform`

`X` is `[nSamples x nSweeps]`. Options: `Parent`, `Sweeps` (`false`), `Band` (`"sem"`, or
`"none"` / `"std"` / `"ci"`), `Confidence` (`0.95`), `Color` (`[0 0.35 0.7]`), `Scale`
(`1e6`), `Unit` (`"\muV"`). The band is drawn only when there are at least two sweeps.

## Contract

- **Orientation.** `bandHalfWidth` and `waveform` take `[nSamples x nSweeps]`, like the
  rest of `+mabr/+analysis`. This is the **transpose** of
  [[mabr.metrics|mabr.metrics-Class-Reference]]`.error_band`, which takes
  `[nSweeps x nSamples]` because it serves the live view.
- **Errors:**

| Identifier | Raised when |
|---|---|
| `mabr:analysis:Plot:sizeMismatch` | `grid`'s `S` is not `[numel(rowVals) x numel(colVals)]` |
| `mabr:analysis:Plot:palette` | The palette name is unknown |

## Usage

```matlab
[S,~,levels,freqs] = s.grid("Level","Frequency",Reduce="mean");
thresh = s.Thresholds.Curated.';

mabr.analysis.Plot.grid(S, s.Time, levels, freqs, Threshold=thresh, Window=[-2 10]);
mabr.analysis.Plot.stack(S(:,1), s.Time, levels);
mabr.analysis.Plot.audiogram(freqs.', thresh, ...
    CI=[s.Thresholds.CILower.'; s.Thresholds.CIUpper.']);
mabr.analysis.Plot.detection(s.Thresholds.Fit{1});
mabr.analysis.Plot.waveform(s.sweeps(1), s.Time, Band="ci", Sweeps=true);

cm = mabr.analysis.Plot.palette(6,"fire");
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: the figures in context
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]]: `plotGrid`, `plotAudiogram`, `plotStack`
- [[mabr.analysis.Threshold|mabr.analysis.Threshold-Class-Reference]]: the fit output `detection` draws
- [[mabr.metrics|mabr.metrics-Class-Reference]]: `t_quantile`, `error_band`
