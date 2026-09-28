# `mabr.ui.ProgressMonitor` Class Reference

Member-by-member reference for the window that says how far the **schedule** has got, as
opposed to what the data looks like:
[+mabr/+ui/ProgressMonitor.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/ProgressMonitor.m).

For the window in context, read [[Running an Experiment]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [Three views, and the default draws nothing](#three-views-and-the-default-draws-nothing)
- [The window sizes itself to the view](#the-window-sizes-itself-to-the-view)
- [Counting: computed from the plan, never accumulated](#counting-computed-from-the-plan-never-accumulated)
- [Cost: no timer of its own](#cost-no-timer-of-its-own)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Preferences](#preferences)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class ProgressMonitor {
        <<handle>>
        +Views$ = simple, bars, heatmap
        +LabelModes$ = counts, percent, none
        +View = 'simple'
        +GroupBy = 'Stimulus'
        +HeatX = ''
        +HeatY = ''
        +Labels = 'counts'
        +MinInterval = 0.2
        +AlwaysOnTop = false
        +Title = 'MABR Acquisition Progress'
        +Figure
        +Container
        +PlotPanel
        +CtrlPanel
        +Axes
        +Controller
        +Schedule
        +Stimuli
        +Counts
        +Targets
        +TrackPatch
        +FillPatch
        +ValueText
        +HeatImage
        +HeatText
        +MsgText
        +ColorBar
        #PlotHeight = 500
        #LiveSweeps
        #Listeners
        +ProgressMonitor(parent)
        +delete()
        +isvalidView()
        +hasPlot()
        +fitToView()
        +listenTo(controller)
        +attach(schedule, stimuli)
        +headerText()
        +reset()
        +refresh(force)
        #tally()
        #scheduledTotals(sch, n)
        #paramTable()
        #groupsBy(name, n)
        #applyViewLayout(force)
    }

    App --> ProgressMonitor : opens on demand, fitToView after placing
    ProgressMonitor --> AcqController : StateChanged, MetricsUpdated, BlockReady, ScheduleComplete
    ProgressMonitor --> Schedule : Runs, RunCounts, runSequence, current()
    ProgressMonitor --> StimulusSet : meta() for grouping
    ProgressMonitor ..> ProgState : appearance(), isTerminal()
```

## Three views, and the default draws nothing

| `View` | What it shows |
|---|---|
| `'simple'` (default) | **No plot at all**: the lamp, the three header labels and the control strip. The header already says how far along the session is, what the rig is doing, and how long is left. A bar underneath would only draw the same number again |
| `'bars'` | One bar per stimulus, or per value of any one stimulus parameter (`GroupBy`). A 5-level × 4-frequency bank gives 20 bars by stimulus, 5 by Level, or 4 by Frequency: the same progress, asked three ways |
| `'heatmap'` | Two parameters: `HeatX` across, `HeatY` up, each cell shaded by how complete that condition is and labelled with its counts or percentage |

The heat map is the one view that shows a **hole**: a condition the bank does not contain
is drawn empty (transparent, unlabelled) rather than as a small number. By default it opens
with frequency across and level up, the orientation published ABR grids use. It picks these
by name (`freq`/`khz`/`carrier` and `level`/`db`/`spl`/`atten`/`inten`), falling back to
the first two parameters. Picking X equal to the parameter already on Y moves Y rather than
leaving the map blank.

Bar colours are the legend: grey track = not started, blue = under way, amber = being
presented right now, green = finished. Beyond 40 bars (`MaxLabelled`) the labels and values
are dropped, and the title suggests grouping by a parameter or using the heat map. Beyond
400 cells (`MaxCells`) the heat map drops its in-cell text.

`Labels` decides what the numbers read as: `'counts'` (`1536 / 6144`), `'percent'` (`25%`),
or `'none'` (the shading speaks for itself). Under `'none'` the header still shows a
percentage.

Grouping dimensions come from `StimulusSet.meta` — the bank's `informativeParams`, numeric
scalars only. A condition here is therefore the same thing as a condition in the offline
pipeline.

## The window sizes itself to the view

`applyViewLayout` collapses the plot row to **one pixel** in the `'simple'` view and restores
it for a plot view. The axes is collapsed, never destroyed, so switching views changes a row
height and a `Visible` flag instead of rebuilding anything. `fitToView` then resizes the
figure:

- **Only the height moves.** The width means the same thing in both forms and is the
  user's to choose.
- **The top edge is held**, so the window grows and shrinks downward rather than jumping
  out from under the pointer that just changed the view.
- The compact height is `CompactHeight` = 152 px. It is a stated constant rather than a
  measurement, because `uigridlayout` cannot report what a `'fit'` would come to before
  layout.
- The plot height is `PlotHeight`, whatever the plot views were last left at (default
  500 px), remembered per rig.

`fitToView` is public for a reason. `mabr.ui.App` restores a remembered **position** with no
minimum height and then calls `fitToView`: the spot is the user's, the height is the view's.
A remembered heat-map height would otherwise reopen the plotless default view as a tall
window with nothing in the middle.

## Counting: computed from the plan, never accumulated

`tally()` rebuilds the numbers on every refresh from the plan:

| Quantity | Source |
|---|---|
| Planned (denominator) | Every presentation in `Schedule.Runs`, summed per stimulus (`scheduledTotals`) |
| Recorded | `Schedule.RunCounts`, credited by the controller at finalization |
| In flight | The current run's live sweep count, paired against `Schedule.runSequence(r)` |

Consequences:

- **Make-up and repeat runs enlarge the plan**, so overall progress correctly steps *back*
  a little when one lands. The work grew.
- The in-flight pairing is the one `AcqController.finalize_run` de-interleaves by, so the
  bar moving mid-run agrees with the count left behind after it.
- `onBlockReady` drops the live count the instant `RunCounts` is credited, and `PrepBlock`
  zeroes it for the next run. Otherwise the same run would be counted twice.
- `scheduledTotals` is cached against `[NumRuns, total presentations]`. Appending a run
  changes that key; a reshuffle does not, and correctly does not trigger a recount.
- In stimulation-only mode nothing is recorded and no live metrics arrive, so bars step once
  per run. The header and title say `stimulation only` / `presentations played`.

The header's time line gives elapsed time and an estimate of what is left. It uses the
measured rate once there is one (more than 5 s elapsed and something done), and before that
`(remaining presentations) × Schedule.MeanISI`. It is always labelled `~`, because a
randomized ISI or an advance criterion makes the duration an expectation.

## Cost: no timer of its own

The window rides the controller's **auxiliary** tick (`MetricsUpdated`, about 2 Hz). It
deliberately does not use the 20 Hz live tick, which belongs to the trace.

- `onMetrics` only stores a number. `refresh(false)` repaints at most every `MinInterval`
  (0.2 s), and then only if the tallies moved (or the one-second clock tick is due).
- The aux tick is now slower than `MinInterval`, so that throttle no longer binds; the rate
  limit has moved upstream to `AcqController.AuxPeriod`. `MinInterval` stays as this
  window's own guarantee against a faster caller.
- State changes, finished blocks and schedule completion call `refresh(true)`.

Nothing is created per refresh. The bars are two patches whose vertices are rewritten, the
heat map is one image whose `CData` is, and the labels are a fixed array of texts whose
`String`s are. Layout is rebuilt only when the view, the grouping or the plan changes.

## Properties

### Constant

| Property | Value |
|---|---|
| `Views` | `{'simple','bars','heatmap'}` |
| `LabelModes` | `{'counts','percent','none'}` |

### Public and settable

Every one of these is what the control strip writes, so a script and the strip drive the
window through the same path.

| Property | Default | Meaning |
|---|---|---|
| `View` | `'simple'` | Validated against `Views` |
| `GroupBy` | `'Stimulus'` | `'Stimulus'` or a parameter name; bars only. Unknown names fall back to `'Stimulus'` |
| `HeatX`, `HeatY` | `''` | Heat map axes. Empty or unknown values are replaced by the defaults described above |
| `Labels` | `'counts'` | Validated against `LabelModes` |
| `MinInterval` | `0.2` s | Minimum spacing between unforced repaints |
| `AlwaysOnTop` | `false` | uifigure `WindowStyle 'alwaysontop'` (the mechanism the main window's pin uses). Restored from prefs at construction; always `false` when embedded, because the host owns its stacking |
| `Title` | `'MABR Acquisition Progress'` | Figure name |

### `SetAccess = private`

| Property | Meaning |
|---|---|
| `Figure` | The uifigure this window owns (Tag `MABR_PROGRESS`), or empty when embedded |
| `Container` | The figure, or the parent passed to the constructor |
| `PlotPanel`, `CtrlPanel`, `Axes` | The plot region, the two-row control strip, and the one `uiaxes` |
| `Controller` | The `mabr.ui.AcqController` being followed, if any |
| `Schedule`, `Stimuli` | The plan followed by `attach` when there is no controller |
| `Counts`, `Targets` | The last tally: presentations done and planned, per stimulus |
| `TrackPatch`, `FillPatch`, `ValueText` | The bars: full-width tracks, filled parts, one value text per bar (empty when too many) |
| `HeatImage`, `HeatText` | The heat map image and one text per cell (empty when too dense) |
| `MsgText`, `ColorBar` | The "nothing to show yet" line and the heat map colorbar |

The drawn objects are public to **read** for the same reason `mabr.ui.LivePlot`'s axes are: a
script, and the verification suite, have to be able to ask what the window is actually
showing, which is not the same question as what it was told.

### Private constants worth knowing

| Constant | Value |
|---|---|
| `BarSpan` / `BarHeight` | `0.80` / `0.62`. The rest of the width is a value gutter, so a number never sits on a bar |
| `MaxLabelled` | `40` bars |
| `MaxCells` | `400` heat-map cells |
| `CompactHeight` / `DefaultPlotHeight` | `152` / `500` px |

## Events

None. The window listens to its controller's `StateChanged`, `MetricsUpdated`, `BlockReady`
and `ScheduleComplete`.

## Methods

| Method | What it does |
|---|---|
| `ProgressMonitor(parent)` | Own uifigure, opened at the compact height, or built into `parent` (which must live in a uifigure, since the layout is `uigridlayout`) |
| `delete()` | Stop listening, remember the plot height, close the figure |
| `isvalidView()` | Is the axes still there? |
| `hasPlot()` | `false` in the `'simple'` view, where the header is the whole report |
| `fitToView()` | Resize the figure's height to the view, holding the top edge (see above) |
| `listenTo(controller)` | Follow an `AcqController`. Re-points rather than stacking listeners, so reopening the window or rebuilding the controller cannot double-count. Reads `controller.Schedule` on every refresh rather than holding it, because `setStimuli` *replaces* the schedule |
| `attach(schedule,stimuli)` | Follow a bare plan with no controller (what a script or the verification script drives). `stimuli` defaults to `schedule.Set`. A controller attached through `listenTo` still wins |
| `headerText()` | `[pct,state,time]` — what the header labels are actually showing, read back |
| `reset()` | Forget the plan and the clock; keep the window and its settings |
| `refresh(force)` | Recompute the tally and repaint what changed. `force` skips the rate limit and the no-change check |

## Preferences

Both in the `MABR` group, per rig:

| Pref | Holds |
|---|---|
| `ProgressOnTop` | `AlwaysOnTop` |
| `ProgressPlotHeight` | `PlotHeight`. Saved when leaving a plot view and on delete, and only if the window is at least `CompactHeight + 60` px tall, so a height that cannot show a plot is never stored |

The window's position is `mabr.ui.WindowPos`'s job, handled by `mabr.ui.App`.

## Usage

```matlab
pm = mabr.ui.ProgressMonitor();       % its own window, 'simple' view
pm.listenTo(controller);              % follow an AcqController
pm.View    = 'heatmap';               % or from the control strip
pm.HeatX   = 'Frequency';
pm.HeatY   = 'Level';
pm.Labels  = 'percent';

[pct,state,time] = pm.headerText();
```

Without a controller:

```matlab
pm = mabr.ui.ProgressMonitor(panel);  % embedded in a uifigure container
pm.attach(schedule, stimulusSet);
pm.refresh(true);
```

`mabr.ui.App` opens it from the toolbar on demand. By default it does not open at Start
(`mabr.ViewPolicy.ProgressMonitor` is `false`; **Settings ▸ Windows to open at Start** can
change that). A **stimulation-only** run opens it regardless, because that mode opens no
other viewer and this is the one window that still fills. Covered by
`tests/verify_progress_monitor.m` (no hardware, no pool), which drives it through
`mabrtest.FakeController`.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — `Runs`, `RunCounts`, `runSequence`, `appendMakeup`
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — the events it rides, and `AuxPeriod`
- [[mabr.ui.ProgState|mabr.ui.ProgState-Class-Reference]] — the lamp colour and state text
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — opens it, places it, calls `fitToView`
- [[mabr.ViewPolicy|mabr.ViewPolicy-Class-Reference]] — whether it opens at Start
- [[Special Modes]] — stimulation only, where this is the only window that fills
