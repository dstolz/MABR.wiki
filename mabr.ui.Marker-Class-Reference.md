# `mabr.ui.Marker` Class Reference

Member-by-member reference for a peak marker on a trace axes:
[+mabr/+ui/Marker.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/Marker.m).

Markers are what latency picks look like on screen; read [[Viewing Your Data]] first for
how they are placed.

## Table of contents

- [Class diagram](#class-diagram)
- [What it replaced](#what-it-replaced)
- [Properties](#properties)
- [Methods](#methods)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class Marker {
        <<handle>>
        +Style
        +Size
        +Color
        +X
        +Y
        +Text
        +FontSize
        +ID
        +MarkerHandle
        +LabelHandle
        +Marker(ax, x, y, txt)
        +draw(ax)
        +move(x, y)
        +delete()
        -isDrawn()
    }

    Trace o-- Marker : Markers, rebuilt by redrawMarkers
    TraceInspector o-- Marker : Markers, draggable
    TraceOrganizer ..> Trace : plotAll redraws
```

Two graphics objects, kept in sync:

```mermaid
flowchart LR
    M["Marker"] --> S["MarkerHandle<br/>filled marker at (X,Y)"]
    M --> L["LabelHandle<br/>attached text"]
    MV["move(x,y)"] --> S
    MV --> L
```

## What it replaced

The legacy `abr.traces.Marker` was broken in three ways:

| Legacy defect | Consequence |
|---|---|
| Constructor named `TraceMarker`, class named `Marker` | The class could not be constructed at all |
| `ID` computed as `fix(rand(1),1e9)` | `fix` takes one argument — an error every time |
| `set.FontSize` was a no-op | The property accepted a value and did nothing |

This version draws a filled marker **and** an attached text label, and keeps the two in
sync.

## Properties

| Property | Type / default | Meaning |
|---|---|---|
| `Style` | `char`, `'v'` | One of `o + * . x d s ^ v > < p h` |
| `Size` | `double`, `36` | Positive, finite |
| `Color` | `(1,3) double`, `[0.85 0.1 0.1]` | |
| `X` / `Y` | `double`, `NaN` | Position in data coordinates |
| `Text` | `(1,:) char`, `''` | The label |
| `FontSize` | `double`, `9` | Positive, finite — and actually applied |

### `SetAccess = private`

| Property | Meaning |
|---|---|
| `ID` | Assigned at construction, `fix(rand(1)*1e9)` |

### `SetAccess = private, Transient`

`MarkerHandle`, `LabelHandle` — the two graphics objects. Transient, so nothing here is
carried into a saved `.torg`: `mabr.ui.Trace` stores markers as **sample indices** and
rebuilds them on load.

## Methods

| Method | What it does |
|---|---|
| `Marker(ax,x,y,txt)` | Construct; draws at once when `ax` is a valid graphics handle. Pass `ax = []` to build it **undrawn** and set `Style`/`Size`/`Color` first — `draw` reads them once |
| `draw(ax)` | (Re)create both graphics objects on `ax` |
| `move(x,y)` | Reposition the marker **and** its label together |
| `set.Text(str)` / `set.FontSize(n)` | Update the label in place |
| `isDrawn()` (private) | Is the label handle still a live graphics object? |
| `delete()` | Remove both graphics objects |

`move`, `set.Text` and `set.FontSize` guard on `isDrawn` (a live `LabelHandle`), so
setting a property on a marker whose axes has been cleared updates the property and
touches no graphics rather than erroring — which matters because the organizer and the
inspector both clear and redraw freely. `Style`, `Size` and `Color` are **not** pushed to
an existing drawing; change them before `draw`, or `draw` again.

> 💡 `mabr.ui.TraceInspector.drawMarkers` is the pattern: `Marker([],t,y,name)`, set
> `Style` (`'v'` for a peak, `'^'` for a trough), `Color`, `Size`, then `draw(ax)` and hook
> `ButtonDownFcn` on both handles for dragging.

## Usage

```matlab
m = mabr.ui.Marker([], 1.8, 0.42, 'I');   % undrawn: style first
m.Style = '^';
m.Color = [0 0.5 0];
m.draw(ax);

m.FontSize = 11;                           % applied to the drawn label
m.move(2.1, 0.38);
delete(m);
```

You rarely construct one directly — `mabr.ui.Trace` rebuilds its markers from sample
indices on every redraw (`X` in ms, `Y` in display units), and `mabr.ui.TraceInspector`
builds its own:

```matlab
tr.setMarkers([142 178 214], {'I','II','III'});
tr.redrawMarkers(ax, yscale);
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.Trace|mabr.ui.Trace-Class-Reference]] — the owner, and the sample-index convention
- [[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]] — where markers are placed
- [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]] — the stack that redraws them
