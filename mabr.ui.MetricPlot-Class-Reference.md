# `mabr.ui.MetricPlot` Class Reference

Member-by-member reference for the online analysis window — **one** metric, computed per
stimulus condition and plotted against the stimulus parameters while the schedule runs:
[+mabr/+ui/MetricPlot.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/MetricPlot.m).

This page is the class card. For what the window is for and how to use it at the bench,
read [[Online Analysis]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [One plot per window, and many windows](#one-plot-per-window-and-many-windows)
- [Where the numbers come from](#where-the-numbers-come-from)
- [The plot adapts to the parameters](#the-plot-adapts-to-the-parameters)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Static methods](#static-methods)
- [The `Style` struct](#the-style-struct)
- [The right-click menu](#the-right-click-menu)
- [Preferences](#preferences)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one. Defaults shown are the class defaults; the
constructor then overwrites the measured settings and `Style` with whatever
`loadDefaults()` returns.

```mermaid
classDiagram
    class MetricPlot {
        <<handle>>
        +Title = 'MABR Online Analysis'
        +Metric = 'rms'
        +Window = [0 10]
        +XParam = ''
        +SeriesParam = ''
        +PlotType = 'auto'
        +UpdateInterval = 1
        +Style
        +Figure
        +Container
        +PlotPanel
        +CtrlPanel
        +Axes
        +Controller
        +CustomFcn
        +CustomName
        +Slot
        +ServedByWorker
        +Stalled
        #Ticker
        #Blocks
        #LiveConds
        #LastValues
        #Rendering
        +MetricPlot(controller, parent)
        +delete()
        +isvalidView()
        +attach(controller)
        +addBlock(block)
        +updateLive(snap, stimuli)
        +setLive(snap, stimuli)
        +clearData()
        +setCustomMetric(fcn, name)
        +refresh()
        +conditions()
        +values()
        +localValues()
        +dataTable()
        #render(force)
        #computeValues()
        #workerValues()
        #pushJob()
        #releaseSlot()
        +plotTypes()$
        +plotTypeNames()$
        +defaultStyle()$
        +loadDefaults()$
        +saveDefaults(d)$
    }

    App --> MetricPlot : opens another on every press
    LivePlot ..> MetricPlot : Analysis… button, via NewAnalysisFcn
    MetricPlot --> AcqController : BlockReady, ScheduleComplete, liveSnapshot()
    MetricPlot --> ConditionStore : fromBlock, fromLive, merge, conditions
    MetricPlot --> ComputeEngine : acquireSlot, setJob, values
    MetricPlot ..> evaluateJobs : in-process evaluation
    MetricPlot ..> online : catalog, validate
```

## One plot per window, and many windows

The window is **deliberately not a singleton**. Each press of the main window's chart
toolbar button, or of the live plot's **Analysis…** button, opens *another* `MetricPlot`,
each with its own metric, analysis window, plot type and look. RMS against level and sweep
correlation against frequency are two plots. Putting them in one window behind a mode switch
would mean you could never see both at once.

`mabr.ui.App` keeps the open windows in an array only so it can re-`attach` them when it
rebuilds the controller and delete them when it closes. A new window opens at a cascade
offset. Only the last one closed has its position remembered, so the saved origin does not
creep across the screen a little further every session.

Controls are split by what they change:

- **The control strip** holds what is *measured*: metric, analysis window, which parameter
  is on which axis, and the refresh interval. These change the numbers.
- **The axes right-click menu** holds how it *looks*. These change the ink only.

Nothing here writes anything. The window is a view over data the acquisition owns.

## Where the numbers come from

Two sources, merged by stimulus ID in `mabr.compute.ConditionStore`:

| Source | How it arrives | Status |
|---|---|---|
| Finalized blocks | `AcqController`'s `BlockReady` event, plus a backfill of `Session.Blocks` in `attach` (one redraw at the end, not one per block) | Authoritative. Artifacts are already excluded and the display filter chain is already applied |
| The run in progress | Pulled from `AcqController.liveSnapshot()` on this window's own timer | Provisional. Drawn with a **hollow ring** and counted in the subtitle (`N acquiring (hollow)`) |

A live condition overrides the finalized data of the same stimulus until its run
finalizes. Repeats and make-up runs of one stimulus **accumulate** rather than replace,
because they add sweeps to that condition.

### Where the arithmetic runs

With **Settings ▸ Background compute workers** on, `attach` takes a **slot** on the metrics
worker (`ComputeEngine.acquireSlot`; `mabr.Config.MaxComputeJobs` = 8 in all). The window's
metric is then evaluated in that process, and every setting change is sent to it
(`pushJob`). If there is no worker, or no free slot, the window evaluates in-process. Both
paths run `mabr.compute.evaluateJobs` over the same condition table, so they agree.

`computeValues` asks the worker first (`workerValues`) and falls back to the in-process
path (`computeLocal`) only when the worker path did not decide the answer:

| Worker state | What the window shows |
|---|---|
| Fresh publish | The worker's values. A publish older than `3·UpdateInterval + 2` s adds `analysis worker N s behind` to the subtitle |
| No new publish, worker alive | The last values the worker gave, with `waiting for the analysis worker`. **Stale is not absent**: the window does not switch to computing in-process just because the worker is slow |
| No new publish, custom metric, nothing yet | Nothing. A custom metric is never evaluated in-process while the worker is alive |
| Worker gone (never launched, or written off) | In-process evaluation |
| This slot is flagged stalled (`Stalled`) | The last worker values, with `this metric hung the analysis worker — choose another`. **Never** evaluated in-process, because a hang here would freeze the GUI, which is the one outcome the worker exists to prevent |

`ServedByWorker` records whether the values on screen came from the worker path (or were
held back because of it).

A metric that throws costs its own point, not the window. It is logged **once per metric**
(`Metric "<name>" errored (…); showing gaps.`), not once per refresh.

### `render` is not re-entrant

`legend()` and `drawnow` both process pending events, so a timer tick can land inside a
render. If it did, it would `cla` the axes out from under the lines the outer call is still
drawing. A render that finds `Rendering` set simply returns, and the next tick draws the
same data.

`render` also skips a redraw when the values (and the worker note) are the ones already on
screen, and only updates the status line. Between runs, every open window would otherwise
rebuild its axes and legend once a second for no change. A setting change always forces a
redraw (`afterSettingChange` calls `render(true)`).

## The plot adapts to the parameters

Parameters are whatever the conditions carry, in first-seen order
(`ConditionStore.paramNames`). These come from each stimulus's `informativeParams`.

**Axes (`axesChoice`).** `XParam = ''` (Auto) takes the first parameter, or `'Stimulus'` (one
point per ID) when there are none. `SeriesParam = ''` (Auto) takes the next parameter, or
`'none'` when there is no other or X is `'Stimulus'`. An explicit choice is always obeyed.
One the bank no longer carries falls back to `'Stimulus'` for X and `'none'` for the
series.

**Plot type (`resolvePlotType`).**

| Situation | Drawn as |
|---|---|
| `PlotType = 'auto'`, X is `'Stimulus'` | Bar per stimulus ID |
| `PlotType = 'auto'`, X is a parameter | Line with symbols, one line per series level, with a legend titled by the series parameter |
| `'heatmap'`/`'contour'`/`'surface'` without two parameters | Lines, with the note `a <type> needs two parameters — showing lines` |
| A map with fewer than two distinct values on either axis | Lines, with the note `not enough conditions for a map yet — showing lines` |

`auto` **never picks a map**. Lines can be read at a glance during acquisition, and the
other forms are one right-click away.

Map details:

- The **heat map** uses indexed axes with the real values as tick labels. Drawing an
  octave-spaced frequency series on a linear grid would make it look evenly spaced.
- Conditions sharing a cell are **averaged**, and a cell with no condition stays `NaN`. It
  is drawn as a hole, never as a zero that could be read as a measurement
  (`gridValues`).
- When a parameter varies but has no axis to vary along, the subtitle says so, and says what
  happened to it: on a map, `N further parameter(s) averaged into each cell`; on lines,
  `N further parameter(s) not distinguished`, because those conditions are drawn on top of
  one another.

## Properties

### Public — what is measured

The control strip writes exactly these. Every setter ends in `afterSettingChange`, which
re-syncs the strip and the menu ticks, saves the preference, pushes the job to the worker,
and forces a redraw.

| Property | Default | Meaning |
|---|---|---|
| `Title` | `'MABR Online Analysis'` | Figure name |
| `Metric` | `'rms'` | A `mabr.metrics.online.catalog` `Key`, or `'custom'` (see `setCustomMetric`) |
| `Window` | `[0 10]` ms | Analysis window relative to stimulus onset. Must be finite with end > start |
| `XParam` | `''` | `''` = Auto, `'Stimulus'` = one point per ID, or a parameter name |
| `SeriesParam` | `''` | `''` = Auto, `'none'` = one series, or a parameter name (the second axis of a map) |
| `PlotType` | `'auto'` | One of `plotTypes()`: `auto`, `line`, `scatter`, `bar`, `heatmap`, `contour`, `surface` |
| `UpdateInterval` | `1` s | Clamped to `[0.25 60]`. An average moves slowly, and without a worker every open window recomputes on the GUI thread. The setter restarts the timer and, with a slot, retunes the worker's cadence for it |
| `Style` | `defaultStyle()` | Every visual decision in one struct (see [below](#the-style-struct)). The setter fills missing fields from the defaults |

### `SetAccess = private`

| Property | Meaning |
|---|---|
| `Figure` | The classic `figure` this window owns (Tag `MABR_METRICPLOT`), or empty when built into a host container |
| `Container` | The figure, or the parent passed to the constructor |
| `PlotPanel`, `CtrlPanel`, `Axes` | The plot region, the 58 px control strip, and the one axes |
| `Controller` | The `mabr.ui.AcqController` being followed, or empty |
| `CustomFcn`, `CustomName` | The adopted user metric and its display name, or `[]`/`''` |
| `Slot` | The job slot held on the metrics worker, or `[]` (no worker, or none free) |
| `ServedByWorker` | Whether the last values came from the worker path |

### Dependent

| Property | Value |
|---|---|
| `Stalled` | `true` when this window holds a slot and `ComputeEngine.isStalled(Slot)` says its metric hung the worker |

### Private constants

| Constant | Value |
|---|---|
| `ControlHeight` | `58` px (two rows of controls) |
| `PrefGroup` / `PrefKey` | `'MABR'` / `'MetricPlot'` |
| `MinInterval` / `MaxInterval` | `0.25` / `60` s |
| `FontSizes` | `[8 9 10 11 12 14 16]` |
| `Markers` | `{'o','s','^','d','v','*','+','x','.','none'}` |
| `LineStyles` | `{'-','--',':','-.','none'}` |
| `Grids` | `{'none','x','y','both'}` |

## Events

None. The window *listens* to its controller's `BlockReady` (adds the block) and
`ScheduleComplete` (refreshes). `attach` replaces those listeners rather than stacking a
second set.

## Methods

| Method | What it does |
|---|---|
| `MetricPlot(controller,parent)` | Both optional. With a controller it attaches to a running acquisition. Without one it views whatever `addBlock` is handed. With `parent` it builds into that container rather than its own figure, the same host seam `mabr.ui.LivePlot` offers. Starts the timer |
| `delete()` | Stops and deletes the timer, releases the worker slot, removes listeners, closes the figure |
| `isvalidView()` | Is the axes still there? |
| `attach(controller)` | Follow a controller: release the old slot, re-point listeners, take a slot on the new controller's metrics worker, backfill `Session.Blocks`, redraw |
| `addBlock(block)` | Fold one finalized `mabr.data.Block` into the store (`ConditionStore.fromBlock` + `merge`) and refresh. Public so a host or a test can drive the window with no engine |
| `updateLive(snap,stimuli)` | Replace the in-progress conditions from a `liveSnapshot` payload (`[]` clears them) and redraw |
| `setLive(snap,stimuli)` | The store half of `updateLive`, without the redraw. Parameters come from `stimuli`, else the controller's bank |
| `clearData()` | Forget every condition, finalized and live (a fresh subject on the same window) |
| `setCustomMetric(fcn,name)` | Adopt a user metric after `mabr.metrics.online.validate` accepts it, and set `Metric = 'custom'`. `name` defaults to `func2str(fcn)` |
| `refresh()` | Pull the live snapshot and redraw. Safe at any time; the timer calls it |
| `conditions()` | Every condition the window would plot, a live one overriding the finalized data of the same stimulus (`ConditionStore.conditions`) |
| `values()` | The plotted numbers as a struct array — `Key`, `Label`, `Params`, `Value`, `NumSweeps`, `Live` — from the worker or in-process, whichever the window is using |
| `localValues()` | The same numbers always evaluated **in this process**, for a test to hold against the worker's answer |
| `dataTable()` | `values()` as a table: `Condition`, one column per parameter, a column named after the metric, `Sweeps`, `InProgress`. This is what the clipboard and CSV exports carry |

> 💡 The **Custom function…** entry at the end of the control strip's Metric dropdown
> resolves a picked `.m` file, puts its folder on the path, and calls `setCustomMetric`.
> Once adopted it stays listed as `Custom: <name>`, so selecting it again does not reopen
> the file dialog. If the file fails validation, the dropdown goes
> back to the metric that was selected before, and the alert points at
> `+mabr/+metrics/+online/custom_template.m`. A custom metric is **not** restored by
> `loadDefaults`, because the file it came from is not remembered, and silently showing a
> different number under the same name would be worse than opening on the default.

## Static methods

| Method | What it does |
|---|---|
| `plotTypes()` | `{'auto','line','scatter','bar','heatmap','contour','surface'}` |
| `plotTypeNames()` | The menu labels for those, in the same order (`'Line + symbols'`, `'Symbols only'`, …) |
| `defaultStyle()` | The default `Style` struct |
| `loadDefaults()` | What a new window opens with: `Style`, `Metric`, `PlotType`, `Window`, `UpdateInterval` from pref `MABR`/`MetricPlot`, checked field by field, falling back to the class defaults |
| `saveDefaults(d)` | Write that struct to the pref with no window in hand. `mabr.ui.App` calls it when a `.mabrcfg` restores an analysis look. It is **not** a broadcast: windows already open keep their own look, and the next one opened wears the restored one |

## The `Style` struct

`defaultStyle()`:

| Field | Default | Menu |
|---|---|---|
| `Palette` | `'lines'` | Series palette (`lines`, `parula`, `turbo`, `cool`, `copper`, `winter`, `gray`), spread across the whole map so three series do not come out as three shades of one colour |
| `SeriesColors` | `struct()` | Per-series colour set by hand, keyed by the series label. Wins over the palette |
| `Colormap`, `ReverseMap` | `'parula'`, `false` | Maps only (`parula`, `turbo`, `jet`, `hot`, `cool`, `bone`, `gray`) |
| `LineStyle`, `LineWidth` | `'-'`, `1.5` | |
| `Marker`, `MarkerSize` | `'o'`, `7` | The hollow "in progress" ring swaps a marker with no interior (`.`, `none`, `*`, `+`, `x`) for `o` |
| `Grid` | `'both'` | `none`/`x`/`y`/`both` |
| `Legend` | `'northeast'` | `off`, `northeast`, `northwest`, `southeast`, `southwest`, `eastoutside`, `best` |
| `FontSize` | `10` | |
| `Theme` | `'light'` | `light`/`dark` |
| `ShowValues` | `false` | Label each point with its value |
| `XScale`, `YScale` | `'linear'` | Log toggles (not applied to maps) |
| `YLimMode`, `YLim` | `'auto'`, `[0 1]` | Manual Y limits (not applied to maps) |
| `Shading`, `View` | `'faceted'`, `[-37.5 30]` | Surface only |
| `ContourLevels` | `12` | Contour only |

## The right-click menu

Every aesthetic is on the axes context menu, which is re-attached to every child after each
render, so right-clicking a line, a bar or the surface opens the same menu:

- Plot type · Series palette (with **Set series colour…** and **Clear custom series colours**)
  · Colormap (maps) with **Reverse** · Marker (+ Size…) · Line (+ Width…) · Grid · Legend
  · Axes (Log X, Log Y, Y limits: auto, Y limits…, Label each point) · Font size · Theme
- **Copy data to clipboard** (tab-separated with a header, which is what a spreadsheet
  expects), **Export data (CSV)…**, **Save image…** (PNG, PDF or TIFF via
  `exportgraphics`), **Copy plot to a new figure** (a *static* copy to annotate while this
  window keeps updating)
- **Reset aesthetics** — `Style = defaultStyle()`

## Preferences

`savePrefs` (private, called from every setting change) writes `Style`, `Metric`,
`PlotType`, `Window` and `UpdateInterval` to pref `MABR`/`MetricPlot`, so the next window
opens looking like the last one you tuned. It is guarded: a rig with no writable prefs does
not lose a window over it. `mabr.ui.App.captureConfiguration` stores `loadDefaults()` as
`cfg.Analysis` in a `.mabrcfg`, because there is no single window to ask.

## Error identifiers

| Identifier | Raised by |
|---|---|
| `mabr:ui:MetricPlot:badMetric` | `setCustomMetric` — the function fails the online-metric contract |
| `mabr:ui:MetricPlot:window` | `set.Window` — not `[start end]` with end after start |
| `mabr:ui:MetricPlot:plotType` | `set.PlotType` — not one of `plotTypes()` |
| `mabr:ui:MetricPlot:alert` (warning) | An alert raised while built into a host container, where there is no figure for a `msgbox` |

## Usage

```matlab
mp = mabr.ui.MetricPlot(controller);   % attached to a running acquisition
mp.Metric      = 'snr';                % a catalog Key
mp.Window      = [1 8];                % ms re onset
mp.XParam      = 'Level';
mp.SeriesParam = 'Frequency';
mp.PlotType    = 'heatmap';

mp.setCustomMetric(@my_metric,'My metric');   % validated first

T = mp.dataTable();                    % what the clipboard/CSV would carry
```

With no engine at all, drive it with blocks:

```matlab
mp = mabr.ui.MetricPlot();
for b = session.Blocks, mp.addBlock(b); end
V = mp.values();
```

Covered by `tests/verify_metric_plot.m` (no hardware, no engine, no pool). The worker path
is covered by `tests/verify_compute_worker.m`.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Online Analysis]] — the window in use
- [[mabr.metrics.online|mabr.metrics.online-Class-Reference]] — the catalog, the context struct, and the custom-metric contract
- [[mabr.compute.ConditionStore|mabr.compute.ConditionStore-Class-Reference]] — the condition table and its merge rule
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — slots on the metrics worker
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — the worker loop and `evaluateJobs`
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — `BlockReady`, `liveSnapshot`
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]] — the Analysis… button
- [[Compute Workers]] — why a user metric runs in its own process
- [[Extending MABR]] — writing a custom metric
