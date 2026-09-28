# `mabr.ui.LivePlot` Class Reference

Member-by-member reference for the live acquisition view:
[+mabr/+ui/LivePlot.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/LivePlot.m).

For the viewer in context, read [[Viewing Your Data]] and [[Running an Experiment]].

## Table of contents

- [Class diagram](#class-diagram)
- [Two regions and a control strip](#two-regions-and-a-control-strip)
- [Two entry points, one render](#two-entry-points-one-render)
- [Multiple parameters: labels, order, groups](#multiple-parameters-labels-order-groups)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [The `update` and `updateStats` payloads](#the-update-and-updatestats-payloads)
- [Display controls](#display-controls)
- [Error bands](#error-bands)
- [The latest sweep scales in rungs](#the-latest-sweep-scales-in-rungs)
- [Label gutters are measured](#label-gutters-are-measured)
- [`render` is not re-entrant](#render-is-not-re-entrant)
- [Settings persist between sessions](#settings-persist-between-sessions)
- [Artifacts are excluded, and reported](#artifacts-are-excluded-and-reported)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one. Defaults shown are decisions.

```mermaid
classDiagram
    class LivePlot {
        <<handle>>
        +Title = 'MABR Live Plot'
        +NewAnalysisFcn = []
        +Layout = 'overlay'
        +GroupBy = ''
        +TimeBase = [-2 10]
        +AmpMode = 'common'
        +ManualLimit = 5e-6
        +ErrorBand = 'none'
        +ConfidenceLevel = 0.95
        +Figure
        +Container
        +PlotPanel
        +CtrlPanel
        +axLatest
        +axMean
        #LatestLadder = [1 2 5 10]
        #LatestShrinkHold = 15
        #Rendering
        #RenderPending
        #Last
        +LivePlot(parent)
        +delete()
        +isvalidView()
        +reset()
        +update(sweeps, tvec, R, target, bad, info)
        +updateStats(stats, info)
        +setFilterText(txt)
        +displaySettings()
        +applySettings(s)
        +savePrefs()
        +loadDefaults()$
        +saveDefaults(d)$
        #render()
        #buildMeanAxes(G)
        #dropStrayAxes()
        #stimulusMeans(S, G)
        #latestLimit(peak)
        #fitLabelGutters(G)
        #pickGutter(cur, want)
        #resolveGrouping(S)
    }

    AcqController --> LivePlot : updateStats every live tick, setFilterText
    Pipeline ..> LivePlot : step() struct is the updateStats payload
    App --> LivePlot : owns the window, sets NewAnalysisFcn
    LivePlot ..> MetricPlot : Analysis… asks the host for one
    LivePlot ..> StimulusSet : info.Params from paramTable
    WindowPos ..> LivePlot : remembers the position
```

## Two regions and a control strip

```mermaid
flowchart TB
    subgraph TOP["top (TopFrac = 0.34)"]
        L["axLatest — the single most recent sweep, full width"]
    end
    subgraph BOTTOM["below"]
        M["axMean — one running mean per stimulus the run presents,<br/>overlaid · separate · grid · stacked"]
    end
    subgraph STRIP["control strip, fixed 30 px"]
        S["Means · Group · Time (ms) · Amp · Manual limit · Analysis…"]
    end
    TOP --> BOTTOM --> STRIP
```

The latest sweep keeps **its own axes**, spanning the full width of the top row. A single
sweep is tens of times larger than an average, so sharing an axis with the means would
flatten them.

> ⚠️ **The onset-contrast correlation bar is gone.** The narrow `ρpost − ρpre` bar that used
> to sit beside the latest sweep (`axCorr`) was removed; the latest-sweep axes now takes the
> whole row. The correlation is still computed — the advance criterion judges it — and
> `update` still accepts an `R` argument, but the view no longer draws it. `info.Intermixed`
> is still read into the options struct but no longer decides anything.

The lower region is the point of the window during an **intermixed** run: the run
interleaves several conditions, so a single pooled average would mix them and show nothing.
Sweeps are attributed to the stimulus that evoked them — the per-onset stimulus index
[[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] passes through, the same
pairing `finalize_run` de-interleaves by — and averaged separately, so the live panels and
the saved blocks agree.

This is a clean object-oriented rebuild of the legacy `abr_live_plot.m`, which used a
persistent handle struct.

## Two entry points, one render

| Entry point | Fed by | Holds a sweep matrix? |
|---|---|---|
| `update(sweeps,tvec,R,target,bad,info)` | A caller that has the sweeps (scripts, tests) | Yes |
| `updateStats(stats,info)` | What `mabr.compute.Pipeline.step` returns — whichever process ran it | No |

Both build the same cached struct (`Last`) and end in the same `render`. `updateStats` is how
the view runs in production: the controller hands it statistics — the latest sweep, the
correlation, the counts, and per condition the mean, SD and counts — whether the DSP worker
(see [[Compute Workers]]) produced them or the controller's own pipeline did. Every band this
window draws is a function of `(mean, SD, n)`, so nothing a sweep matrix could add is
missing. `stimulusMeans` branches once: `mabr.metrics.error_band` over sweeps, or
`mabr.metrics.band_from_stats` over the published SD — term for term the same arithmetic.

## Multiple parameters: labels, order, groups

A bank almost never varies along one dimension — the ordinary ABR run is a Frequency × Level
grid. Handed `info.Params` (what `mabr.stim.StimulusSet.paramTable` returns), the view uses
the parameters three ways:

- **Labels.** Conditions are named by the parameters that actually vary (`8 kHz, 30 dB`),
  never by a constant one. A blocked run's single mean is named the same way, in the overlaid
  axes' title.
- **Order.** Means are sorted by those parameters, group parameter first, rather than by the
  order the schedule presented them.
- **Groups.** One parameter (`GroupBy`) decides the colours — one hue per group, ramping
  pale-to-full along the within-group parameter, so a level series looks like a series — and
  the two parameter-aware layouts.

Which parameters count as varying is settled at the **bank**, not the run:
`AcqController.stimParams` tabulates the whole bank and hands over the run's rows with
`Varying` included, because a blocked run holds one condition and varies nothing. `LivePlot`
computes `Varying` itself only when the caller supplies none.

`GroupBy` resolution (`pickGroupCol`):

| `GroupBy` | Result |
|---|---|
| `''` (auto) | `Frequency` if the run varies it; else the coarsest varying parameter (fewest distinct values, so a grid comes out wide and short) |
| `'none'` | No grouping |
| a parameter name | That parameter — or auto, if the run does not vary it (the Group menu re-derives itself from the run, so this settles by itself) |
| *any*, with only **one** varying parameter | No grouping: a single dimension is the series itself |

Without parameters altogether nothing changes: the view is the ID-labelled,
presentation-ordered list it always was. A run with a single condition is drawn as
`'overlay'` whatever `Layout` says.

## Properties

### Public

| Property | Default | Meaning |
|---|---|---|
| `Title` | `'MABR Live Plot'` | Figure name when the view owns its figure |
| `NewAnalysisFcn` | `[]` | Zero-argument handle the **Analysis…** button calls. [[mabr.ui.App\|mabr.ui.App-Class-Reference]] points it at its own `onMetricPlot`. Empty ⇒ the button is shown but disabled |

### Display settings (public)

Each has a validating setter that lands in `afterSettingChange`, which re-syncs the control
strip and the right-click menu and redraws from the cached `Last` — so a change is visible at
once, **between runs too**. The setters never write the preference (see
[Settings persist between sessions](#settings-persist-between-sessions)).

| Property | Default | Meaning |
|---|---|---|
| `Layout` | `'overlay'` | `'overlay'` · `'separate'` · `'grid'` · `'stacked'` |
| `GroupBy` | `''` | `''` (auto), `'none'`, or a parameter name — free text, since which names exist is the bank's business |
| `TimeBase` | `[-2 10]` ms | Must be increasing. The negative half is the pre-onset baseline; clamped at draw time to what was actually recorded |
| `AmpMode` | `'common'` | `'each'` · `'common'` · `'manual'` |
| `ManualLimit` | `5e-6` V | The ± limit `'manual'` uses; must be positive and finite |
| `ErrorBand` | `'none'` | `'none'` · `'std'` · `'sem'` · `'ci'` |
| `ConfidenceLevel` | `0.95` | Strictly between 0 and 1; used by `'ci'` |

### `SetAccess = private`

| Property | Meaning |
|---|---|
| `Figure` | The figure, when the view built its own (Tag `MABR_LIVEPLOT`); empty when built into a container |
| `Container` | The figure or the supplied container the view lives in |
| `PlotPanel`, `CtrlPanel` | The plot region and the fixed-height control strip |
| `axLatest` | The latest-sweep axes |
| `axMean` | One axes (overlay), one per stimulus (separate/grid), or one per group (stacked) |

### Private constants (the ones that are decisions)

| Constant | Value | Role |
|---|---|---|
| `PrefGroup` / `PrefKey` | `'MABR'` / `'LivePlot'` | Where the display settings persist |
| `RecentColor` / `ArtifactColor` | `[0.2 0.6 1]` / `[0.85 0.15 0.1]` | Latest sweep, kept / rejected |
| `ControlHeight` | `30` px | The control strip's fixed height |
| `TilesPerCol` | `4` | Separate plots stack this deep before columning |
| `StackCols` | `4` | Stacked groups sit this many across before wrapping |
| `MaxLegend` | `12` | Overlaid means beyond this get no legend |
| `BandAlpha` | `0.18` | Error-band patch opacity |
| `CILevels` | `[0.90 0.95 0.99]` | Confidence levels the right-click menu offers |
| `TopFrac` | `0.34` | Vertical split: latest sweep above, means below |
| `LatestRightWide` / `OverlayRight` | `0.97` / `0.81` | Fixed right edges; left edges are measured |
| `MinGutter` / `MaxGutter` | `0.02` / `0.30` | Bounds on a measured label gutter |
| `LatestLadder` | `[1 2 5 10]` | The 1-2-5 rungs the latest-sweep limit stands on |
| `LatestShrinkHold` | `15` | Refreshes a smaller rung must suffice before the scale steps down (~0.75 s at 20 Hz) |

### Private state worth knowing about

| Property | Role |
|---|---|
| `Last` | The last payload, re-rendered on any setting change |
| `LatestLim`, `LatestShrink` | Current latest-sweep rung (V; 0 = none yet) and the shrink counter |
| `LeftGutter`, `ColGutter`, `LatestGutter`, `GutterKey` | Measured label margins and what they were measured for |
| `Rendering`, `RenderPending` | The re-entrancy guard |
| `PanelPx` | Cached plot-panel width in pixels (updated by `relayout`) |
| `LastGroup` | Last resolved grouping, for a re-fit on resize |

## Methods

| Method | What it does |
|---|---|
| `LivePlot(parent)` | Own figure, or build into a supplied container. Applies `loadDefaults()` **before** building, so the strip is drawn from the stored look |
| `delete()` | Deletes the figure if the view owns one |
| `isvalidView()` | Is the plot panel still there? |
| `reset()` | Forget the run just finished: drops `Last`, blanks the traces and bands, and drops the latest-sweep rung (`LatestLim = 0`) so the next run is scaled on its own evidence |
| `update(sweeps,tvec,R,target,bad,info)` | Refresh from sweeps |
| `updateStats(stats,info)` | Refresh from `Pipeline.step` statistics |
| `setFilterText(txt)` | Caption the latest-sweep axes with the display filter chain in force |
| `displaySettings()` | The seven display settings as one struct |
| `applySettings(s)` | Inverse of `displaySettings`, field by field; an invalid field is logged and skipped |
| `savePrefs()` | Write `displaySettings()` to the pref (guarded) |

> 💡 **`reset()` leaves the axes alone.** The next run rebuilds them for its own stimulus
> list on the first refresh, and rebuilding here would flash an empty grid in between.

`setFilterText` rides on the latest axes' **subtitle** — the one caption nothing else
claims (the sweep count owns the title, the artifact readout owns the top-left corner).
The whole point of the filter dialog is that these traces are *not* the raw signal.

## Static methods

| Method | What it does |
|---|---|
| `loadDefaults()` | What a new view opens with: the class defaults overlaid with whatever the pref holds, field by field. Never throws |
| `saveDefaults(d)` | Write the pref with no window in hand — what `App` does when a configuration file restores a live-view look while no live view is open |

## The `update` and `updateStats` payloads

`update`'s arguments:

| Argument | Shape | Meaning |
|---|---|---|
| `sweeps` | `[nSweeps × nSamples]` | Empty ⇒ `reset()` |
| `tvec` | `[1 × nSamples]`, **seconds** | Spans the pre-onset baseline *and* the response |
| `R` | scalar | The correlation (accepted; no longer drawn) |
| `target` | scalar | Target sweep count, shown in the latest-sweep title |
| `bad` | `[1 × nSweeps]` logical | Sweeps flagged as artifact |
| `info` | struct, optional | See below |

`updateStats(stats,info)` takes the `Pipeline.step` struct — it reads `Time`, `Corr`,
`Latest`, `LatestBad`, `LatestStim`, `NumSweeps`, `NumArtifacts`, and per condition
`Stimuli`, `Mean`, `SD`, `CondCounts` (`[clean total rejected]` columns). Rows are in
`stats.Stimuli` order and are mapped by stimulus index, not position. `NumSweeps < 1` ⇒
`reset()`. Its `info` is `update`'s plus an optional `.target`.

| `info` field | Meaning |
|---|---|
| `.StimIndex` | `[1 × nSweeps]` stimulus behind each sweep (`update` only) |
| `.Stimuli` | `[1 × nStim]` stimuli this run presents |
| `.Labels` | `{1 × nStim}` fallback label for each, used where `.Params` cannot name the condition |
| `.Params` | `.Names {1×nP}`, `.Values [nStim×nP]` row-aligned with `.Stimuli`, optional `.Varying (1×nP)`, `.Units {1×nP}` |
| `.Intermixed` | Accepted for compatibility; no longer used by the view |
| `.DetrendPoly`, `.SmoothSpan` | Cosmetic post-processing of the means (the band is smoothed with its mean but never detrended) |
| `.target` | `updateStats` only: the run's presentation count |

**Omit `info` and every sweep counts as one condition** — the window degenerates to the old
single-mean view.

## Display controls

The strip along the bottom — **Means**, **Group**, **Time (ms)** from/to, **Amp**, the
manual limit (typed in the displayed unit), and **Analysis…** — writes exactly the public
properties. The Group menu offers the run's own varying parameters and is rebuilt only when
that list changes, so it does not drop the mouse mid-click at 20 Hz.

| `Layout` | Arrangement |
|---|---|
| `'overlay'` | All means on one axes, a small in-axes legend (dropped past `MaxLegend`) |
| `'separate'` | One tile each, down a column before across |
| `'grid'` | One tile per condition: groups across columns, the within-group parameter up the rows with the largest at the top, short columns bottom-aligned — the live analogue of `abr_analysis/plotABRGrid` |
| `'stacked'` | One axes per group, its conditions offset into it and **named on the y axis** — the y ticks are the labels, so a threshold series needs no legend |

| `AmpMode` | Use it when |
|---|---|
| `'each'` | Levels differ by 40 dB and every stimulus should autoscale to its own response (every tile then keeps its tick labels) |
| `'common'` | An amplitude difference *between* conditions is the thing you are looking for |
| `'manual'` | You want the scale to stop moving. Switching into it seeds `ManualLimit` from what is on screen; typing a limit selects it |

> ⚠️ **Overlaid means share one axes and therefore one scale**, so `'each'` collapses to
> `'common'` there. In `'stacked'` the mode sets the offset between traces the same way, per
> group or shared.

**Analysis…** calls `NewAnalysisFcn` and opens *another* online-analysis window
([[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]]) every press. It is here because
the moment you want a metric plotted across conditions is the moment you are staring at the
traces. The view knows nothing about controllers or how many analysis windows exist.

## Error bands

Chosen from the **right-click menu** over the means (a flat radio list: None · ± 1 SD ·
± 1 SEM · 90 / 95 / 99 % confidence) — a menu rather than a strip control because the strip
is full at the window's minimum width.

| `ErrorBand` | Describes | Framed by the axes? |
|---|---|---|
| `'std'` | How much a single sweep varies; does not shrink as sweeps accumulate | **No** — it is drawn and left to run off the axes |
| `'sem'` | How well the mean is pinned down | Yes |
| `'ci'` | Student-t interval for the mean at `ConfidenceLevel` (`mabr.metrics.t_quantile`, no Statistics Toolbox) | Yes |

The asymmetry is deliberate: an SD band on an ABR is tens of times the average, and folding
it into the limit would squash every mean to a flat line. `stimulusMeans` returns one bundle
(`.M`, `.E`, `.A` = what the axes must fit, `.counts`, `.rejected`) so traces, limits, stack
spacing and the Manual seed all describe the same sweeps. A condition with fewer than two
clean sweeps gets **no** band rather than one of zero width. The band is named in the mean
axes' y label (`Mean ± 1 SEM (µV)`), or in the stack title under `'stacked'`.

## The latest sweep scales in rungs

The latest-sweep axes scales on its own under every `AmpMode`, including `'manual'` — but
not to its peak. A limit that tracks a sweep's own peak grows with the thing being measured
and destroys the one comparison a raw sweep is watched for (is this one bigger than the
last?). So `latestLimit` quantizes to the `LatestLadder` 1-2-5 rungs and moves a whole rung
at a time:

- **up** the instant a sweep would not fit — clipping is never the better trade;
- **down** only after the smaller rung has sufficed for `LatestShrinkHold` consecutive
  refreshes, so one big sweep does not leave the scale walking back down.

The rung already stands clear of the data, so it is the one limit applied unpadded, which
also puts the ticks on it. `reset()` drops it.

## Label gutters are measured

The y axis labels always have room, in every layout and at any window size.
`fitLabelGutters` reads each axes' `TightInset` after a refresh and re-tiles around it;
`meanPositions` is the single place a tile's rectangle is decided, so the axes that get
built and the axes that get moved cannot disagree. This matters most in `'stacked'`, where
every column of stacks carries condition names — a margin sized for three-digit microvolts
would draw `60 dB (136)` across the neighbouring tile's trace.

`pickGutter` grows a gutter the instant the labels need it and shrinks it only once there is
real room to give back; the asymmetry stops the fit oscillating as MATLAB relabels a
narrower axes with shorter ticks. Measuring is keyed (`gutterKey`: layout, panel width in
pixels, label *lengths*) so it only happens when the answer could have changed — never on a
plain refresh where a count ticks from 136 to 137.

## `render` is not re-entrant

`legend()` and `drawnow` both process the event queue, so a live tick can land *inside* a
render started by a control callback (or vice versa), and the inner call would rebuild the
mean axes the outer one still holds handles to. `render` therefore sets `Rendering` and, if
called again meanwhile, sets `RenderPending` and returns; the outer pass runs **one** more
`renderOnce` from the newest `Last` when it finishes. Unlike `MetricPlot` (which simply
skips), a pending render is remembered, because a setting changed *between* runs has no
timer tick behind it and would otherwise never appear.

`buildMeanAxes` additionally calls `dropStrayAxes`, deleting any axes on the plot panel the
view is not holding — so an orphan from any cause cannot outlive the next change of
arrangement. Both are covered by `tests/verify_live_plot.m`.

## Settings persist between sessions

`displaySettings` / `applySettings` / `savePrefs` / `loadDefaults` / `saveDefaults` persist
the seven display settings in pref `MABR`/`LivePlot` — the same idiom
[[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] follows. A new window opens on
the layout, grouping, time base, scaling and error band the last one was left showing.

> 🔑 The pref is written **only** from the control strip and the right-click menu — a user
> choosing a look — never from a property setter. A script (or a verification script)
> driving the view is not a preference.

The same struct is `cfg.LiveView` in a `.mabrcfg` configuration file; see
[[mabr.ui.App|mabr.ui.App-Class-Reference]]. Covered by `tests/verify_view_prefs.m`.

## Artifacts are excluded, and reported

Sweeps flagged in `bad` (or counted as rejected in `stats.CondCounts`) are **excluded from
the running means** — one electrode pop otherwise smears across the whole average. They are
reported instead: the count and rate appear **in red** in the latest axes' top-left corner,
and the latest sweep is **drawn in red** when it was the one rejected. The readout is silent
when nothing has been rejected. A condition with every sweep rejected shows no mean at all
rather than a flat line at zero.

## Error identifiers

| Identifier | Raised by |
|---|---|
| `mabr:ui:LivePlot:timeBase` | `TimeBase` not increasing |
| `mabr:ui:LivePlot:manualLimit` | `ManualLimit` not a positive finite number |
| `mabr:ui:LivePlot:confidenceLevel` | `ConfidenceLevel` outside (0, 1) |

`Layout`, `AmpMode` and `ErrorBand` validate through `validatestring`.

## Usage

```matlab
lp = mabr.ui.LivePlot();
lp.Layout    = 'grid';
lp.GroupBy   = 'Frequency';
lp.TimeBase  = [-1 8];
lp.ErrorBand = 'sem';

P = struct('Names',{{'Frequency','Level'}}, 'Values',[8 30; 8 60; 16 30; 16 60], ...
           'Units',{{'kHz','dB'}});
info = struct('StimIndex',stimIdx, 'Stimuli',1:4, ...
              'Labels',{{'a','b','c','d'}}, 'Params',P);
lp.update(sweeps, tvec, R, 512, bad, info);

lp.setFilterText('10-3000 Hz, 60 Hz notch');
s = lp.displaySettings();        % what a configuration file stores
lp.reset();
```

Attached to a controller, this all happens by itself:

```matlab
controller.setLivePlot(lp);      % the 20 Hz live tick drives updateStats()
```

Covered by `tests/verify_live_plot.m` and `tests/verify_view_prefs.m` — no hardware.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — what calls `updateStats`
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — what produces the statistics
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — what Analysis… opens
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — `paramTable`, the source of `info.Params`
- [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]] — what `setFilterText` reports
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]] — what fills `bad`
- [[mabr.metrics|mabr.metrics-Class-Reference]] — `error_band`, `band_from_stats`, `t_quantile`
- [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]] — the after-the-fact view
- [[Viewing Your Data]] · [[Compute Workers]] · [[Stimulus Pipeline]]
