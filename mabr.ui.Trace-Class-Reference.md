# `mabr.ui.Trace` Class Reference

Member-by-member reference for one waveform in the stacked view:
[+mabr/+ui/Trace.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/Trace.m).

Read [[Viewing Your Data]] first for the organizer it lives in.

## Table of contents

- [Class diagram](#class-diagram)
- [The display equation](#the-display-equation)
- [Properties](#properties)
- [Dependent properties](#dependent-properties)
- [Methods](#methods)
- [Markers are sample indices](#markers-are-sample-indices)
- [The error band](#the-error-band)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class Trace {
        <<handle>>
        +Data
        +Time
        +Label
        +StimID
        +Color
        +YOffset
        +Gain
        +LineWidth
        +Visible
        +Selected
        +ShowLabel
        +MarkerLocs
        +MarkerText
        +ID
        +Sweeps
        +BandLo
        +BandHi
        +DisplayName
        +LineHandle
        +LabelHandle
        +BandHandle
        +Markers
        #BandAlpha$ = 0.18
        +Trace(data, time, label, stimID)
        +amplitude()
        +displayY(yscale)
        +plot(ax, yscale, labelX)
        +setBand(lo, hi)
        +clearBand()
        +hasBand()
        +drawBand(ax, yscale)
        +setMarkers(locs, txt)
        +redrawMarkers(ax, yscale)
        +addMarker(ax, x, y, txt)
        +clearMarkers()
        +toStruct()
        +delete()
        +onoff(tf)$
        +fromStruct(s)$
    }

    TraceOrganizer o-- Trace : Traces
    Trace o-- Marker : Markers
    TraceInspector --> Trace : shared handle, setMarkers
    Block ..> Trace : addBlock uses ADC.SweepMean + CleanSweepData
    TraceOrganizer ..> Trace : computeBands, setBand
```

A clean rebuild of the legacy `abr.traces.Trace`, without the `abr.ABR` / `abr.Buffer`
coupling that made it inseparable from an acquisition object.

## The display equation

```
display y = Data * yscale * Gain + YOffset
```

| Term | Owned by | Role |
|---|---|---|
| `yscale` | `TraceOrganizer.yscale()` | The **common** normalization, computed from the spacing and `YScaling` |
| `Gain` | this trace | The per-trace deviation from it |
| `YOffset` | this trace | Where it sits in the stack |

> 🔑 **That split is the point.** "Make *this one* bigger" changes `Gain` and never
> perturbs the shared scale — so relative amplitudes across the rest of the series stay
> comparable.

In per-trace normalization mode (`TraceOrganizer.NormalizeEach`) each trace is instead
scaled to its own peak, and `amplitude()` is what supplies that peak.

## Properties

| Property | Type / default | Meaning |
|---|---|---|
| `Data` | `(:,1) double` | The display waveform — normally a mean sweep |
| `Time` | `(:,1) double` | Seconds |
| `Label` | `(1,:) char` | Descriptive label, e.g. the informative params |
| `StimID` | `(1,:) char` | Stimulus ID from the stimulus package |
| `Color` | `(1,3) double`, `[0 0 0]` | The organizer assigns one from its `Colors` cycle |
| `YOffset` | `double`, `0` | Vertical position in the stack |
| `Gain` | `double`, `1` | Per-trace amplitude, positive and finite |
| `LineWidth` | `double`, `1` | |
| `Visible` | `logical`, `true` | |
| `Selected` | `logical`, `false` | |
| `ShowLabel` | `logical`, `true` | |
| `MarkerLocs` | `(1,:) double` | **Sample indices into `Data`** |
| `MarkerText` | `(1,:) cell` | |
| `ID` | `double`, `0` | Assigned by the organizer: position at the time it was added |
| `Sweeps` | `(:,:) double`, `[]` | `[nSamples x nSweeps]` — the sweeps the mean was taken over, when the caller has them. Travels with the trace (and into a version-4 `.torg`), so the band statistic is still a question a loaded view can be asked |
| `BandLo` / `BandHi` | `(:,1) double`, `[]` | The error band as **offsets from `Data`**, one per sample — set by the organizer through `setBand`, not computed here |

### `SetAccess = private, Transient`

`LineHandle`, `LabelHandle`, `BandHandle` (the band's `patch`), and `Markers`
(`(1,:) mabr.ui.Marker`). Transient because graphics handles have no business in a saved
`.torg` file — `toStruct`/`fromStruct` carry the state, not the objects.

### Private constant

`BandAlpha = 0.18` — the band patch's opacity, the same as `mabr.ui.LivePlot`'s.

## Dependent properties

| Property | Meaning |
|---|---|
| `DisplayName` | What the on-plot label reads: `StimID`, else `Label`, else `Trace <ID>` — with `(x<gain>)` appended whenever `Gain` is not 1, so a trace drawn larger than its neighbours says so |

## Methods

| Method | What it does |
|---|---|
| `Trace(data,time,label,stimID)` | Construct |
| `amplitude()` | Peak absolute amplitude — **or `1`** for an empty/degenerate trace, so callers can divide by it safely |
| `displayY(yscale)` | The display equation above |
| `plot(ax,yscale,labelX)` | Draw the band (first, so the line sits over its own shading), the line, the label in the left margin, and the markers. A selected trace is drawn 2 px heavier with a bold label |
| `setBand(lo,hi)` | Install a band as offsets from `Data`. Anything that is not one offset per sample **clears** the band rather than drawing a partial one |
| `clearBand()` | Drop the band and hide its patch |
| `hasBand()` | Is there a band the length of `Data`? |
| `drawBand(ax,yscale)` | Draw (or update) the band patch |
| `setMarkers(locs,txt)` | Define markers by **sample index**, replacing any there were; indices outside `Data` are dropped. `txt` optional, defaults to sequential numbers (`1`, `2`, …) |
| `redrawMarkers(ax,yscale)` | Reposition after a rescale |
| `addMarker(ax,x,y,txt)` | Backwards-compatible entry point: `x` is time in **ms**, snapped to the nearest sample |
| `clearMarkers()` | |
| `toStruct()` / `fromStruct(s)` | Round-trip the complete display state, `Sweeps` and the band offsets included. `fromStruct` only sets the fields a struct actually has, so an older `.torg` trace loads |
| `delete()` | Delete the markers, line, label and band patch |
| `onoff(tf)` (static) | Plain `'on'`/`'off'` |

> 💡 **`onoff` returns plain char rather than `matlab.lang.OnOffSwitchState`**, which is
> newer than the R2018b floor the class was written against.

`addMarker(ax,x,y,txt)` ignores `ax` and `y`: the position is recomputed from the sample on
the next `redrawMarkers`.

## Markers are sample indices

`MarkerLocs` holds **indices into `Data`**, not plotted coordinates. That single choice is
what lets a marker follow its trace through:

- rescaling (`Gain`, `YScaling`, `NormalizeEach`),
- restacking (`YOffset` changes),
- and a `.torg` save/load round-trip.

`addMarker` exists for callers that only have a time in milliseconds; it snaps to the
nearest sample so the marker still tracks later rescaling.

`mabr.ui.TraceInspector` writes here on **Apply & Close**, in temporal order, so the
markers a trace carries read left to right whatever order the inspector's table was in.

## The error band

The band is drawn by the trace but **decided by the organizer**: `TraceOrganizer`
computes the offsets with `mabr.metrics.band_edges` from `Sweeps` once per change of
statistic and hands them over with `setBand`, so switching statistic costs one pass over
the sweeps rather than one per redraw.

- **Offsets rather than edges**, because `Data` is a display trace — possibly detrended and
  smoothed — and the band is still the right width about it. `drawBand` scales and offsets
  it exactly as `displayY` scales the trace, so the two cannot come apart.
- **One closed polygon**: the lower edge left to right, the upper edge back again. A band
  with any non-finite edge is **blanked outright** rather than drawn with a gap — a patch
  is one face, and a NaN vertex makes the polygon undefined rather than open (the same rule
  `mabr.ui.LivePlot` follows).
- The patch is non-pickable and sent to the bottom of the axes, so it never intercepts the
  click that selects or drags the trace.

## Usage

```matlab
tr = mabr.ui.Trace(y, t, '8 kHz, 60 dB', 'pip_8k_60');
tr.Color = [0.2 0.4 0.8];
tr.Gain  = 1.5;

tr.setMarkers([142 178 214], {'I','II','III'});

tr.Sweeps = sweeps;               % [nSamples x nSweeps]
[lo, hi]  = mabr.metrics.band_edges(sweeps.', 'sem', 0.95);
tr.setBand(lo, hi);

s  = tr.toStruct();               % what a .torg holds
tr2 = mabr.ui.Trace.fromStruct(s);
```

Normally the organizer builds them for you:

```matlab
tr = org.addTrace(y, t, label, stimID, sweeps);
org.addBlock(blk);                 % from a finalized Block's SweepMean
org.setErrorBand('sem');           % the organizer computes every band
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]] — the stack, and `yscale`
- [[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]] — what writes `setMarkers`
- [[mabr.ui.Marker|mabr.ui.Marker-Class-Reference]] — what `Markers` holds
- [[mabr.data.Block|mabr.data.Block-Class-Reference]] — where `Data` usually comes from
