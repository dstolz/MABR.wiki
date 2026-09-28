# `mabr.ui.TraceOrganizer` Class Reference

Member-by-member reference for the stacked-waveform viewer:
[+mabr/+ui/TraceOrganizer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/TraceOrganizer.m).

For the viewer in context, read [[Viewing Your Data]] and [[Running an Experiment]].

## Table of contents

- [Class diagram](#class-diagram)
- [What it replaced](#what-it-replaced)
- [Properties](#properties)
- [Methods](#methods)
- [Three routes to every command](#three-routes-to-every-command)
- [Keyboard](#keyboard)
- [Live during a run](#live-during-a-run)
- [One notebook, not two](#one-notebook-not-two)
- [Error bands](#error-bands)
- [Double-click to measure](#double-click-to-measure)
- [Saving a view](#saving-a-view)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class TraceOrganizer {
        <<handle>>
        +YSpacing = 1
        +YScaling = 0.8
        +Colors
        +NormalizeEach = false
        +ShowLabels = true
        +ErrorBand = 'none'
        +ConfidenceLevel = 0.95
        +BootReps = 1000
        +Traces
        +Notes
        +NotesOwned = true
        +Figure
        +Axes
        #GainStep$ = 1.25
        #SpacingStep$ = 1.25
        #FileFilter$
        #FileVersion$ = 4
        #CILevels$ = [0.90 0.95 0.99]
        #BlockListener
        #Inspector
        #NotesView
        +TraceOrganizer()
        +isvalidView()
        +setErrorBand(mode, conf)
        +listenTo(controller)
        +useNotes(store)
        +stopListening()
        +addBlock(block)
        +addTrace(data, time, label, stimID, sweeps)
        +clear()
        +show()
        +refresh()
        +toggleVisible(idx)
        +selectedIndices()
        +targetIndices()
        +select(idx, extend)
        +scaleTraces(factor, idx)
        +resetGain(idx)
        +setSpacing(spacing)
        +restack()
        +moveTrace(idx, delta)
        +removeTraces(idx)
        +markPeaks(idx)
        +clearMarkers(idx)
        +showNotes()
        +inspectTrace(idx)
        +saveView(file)
        +loadView(file)
        #onBlockReady(e)
        #ensureNotesView()
        #restoreNotes(V)
        #onInspectorApplied()
        #closeInspector()
        #pruneInspector()
        #menuSpec()
        #computeBands(idx)
        #cycleBand()
        #yscale()
    }

    TraceOrganizer o-- Trace : Traces
    Trace o-- Marker : Markers
    TraceOrganizer --> TraceInspector : at most one at a time
    TraceOrganizer --> SessionNotes : Notes, own or the session's
    TraceOrganizer --> Notes : NotesView, one per organizer
    AcqController ..> TraceOrganizer : BlockReady
    App --> TraceOrganizer : listenTo, WindowPos
    TraceOrganizer ..> Icon : toolbar glyphs
    TraceOrganizer ..> hideAxesToolbar : its axes
```

How a block becomes a trace:

```mermaid
flowchart LR
    B["Block"] -->|"ADC.SweepMean"| T["Trace"]
    B -->|"ADC.CleanSweepData"| SW["Trace.Sweeps"]
    B -->|"stimulus ID"| T
    SW -->|"band_edges"| BD["BandLo / BandHi"]
    T --> S["stacked axes<br/>Data*yscale*Gain + YOffset"]
    BD --> S
    T -->|double-click| I["TraceInspector"]
    I -->|"Apply and Close"| T
```

## What it replaced

A rebuilt, self-contained version of the legacy `abr.traces.Organizer`. Gone with it: the
broken legacy `Group`/`Marker` classes and the **`user32.dll` mouse hook**. Interaction now
uses standard figure callbacks and the fixed
[[mabr.ui.Marker|mabr.ui.Marker-Class-Reference]].

It is a **classic `figure`** (named `MABR Trace Organizer`, tagged `MABR_TRACEORG_<n>`)
with one `axes`, which — like every axes MABR creates — has the interactive axes toolbar
switched off through `mabr.ui.hideAxesToolbar` (see
[[mabr.ui functions|mabr.ui-Functions-Class-Reference]]); the organizer's own amplitude,
spacing and drag controls are how the stack is adjusted. The figure is rebuilt every time a
closed organizer is shown again; `mabr.ui.App` remembers its position under the
[[mabr.ui.WindowPos|mabr.ui.WindowPos-Class-Reference]] key `TraceOrganizer`.

## Properties

### Public

| Property | Default | Meaning |
|---|---|---|
| `YSpacing` | `1` | Vertical spacing between traces |
| `YScaling` | `0.8` | Shared amplitude normalization — the fraction of the spacing the largest peak spans |
| `Colors` | `lines(7)` | Trace colour cycle |
| `NormalizeEach` | `false` | Scale each trace to its own peak, instead of one common factor |
| `ShowLabels` | `true` | Stimulus ID labels beside each trace |
| `ErrorBand` | `'none'` | `'none'` / `'std'` / `'sem'` / `'ci'` / `'boot'` — see [Error bands](#error-bands). Validated; setting it recomputes and redraws |
| `ConfidenceLevel` | `0.95` | Shared by `'ci'` and `'boot'`; strictly between 0 and 1 (`mabr:ui:TraceOrganizer:conf`) |
| `BootReps` | `1000` | Resamples for `'boot'`; a finite count ≥ 2 (`mabr:ui:TraceOrganizer:bootReps`) |

Setting any of the three band properties at the command line does exactly what picking it
off the menu does — the setters call the same recompute-and-redraw path.

### `SetAccess = private`

| Property | Type | Meaning |
|---|---|---|
| `Traces` | `(1,:) mabr.ui.Trace` | The stack |
| `Notes` | `mabr.data.SessionNotes` | The rig notebook these traces belong to — the organizer's own, or the running session's once adopted |
| `NotesOwned` | `logical`, `true` | Is `Notes` this organizer's own? Decides whether `loadView` may install a `.torg`'s notes |
| `Figure`, `Axes` | Transient | Readable so callers can export or annotate the view |

### Private constants

| Constant | Value |
|---|---|
| `GainStep`, `SpacingStep` | `1.25` (multiplicative) |
| `FileFilter` | `*.torg` |
| `FileVersion` | `4` |
| `CILevels` | `[0.90 0.95 0.99]` — the confidence levels the Band menu offers |

## Methods

| Method | What it does |
|---|---|
| `TraceOrganizer()` | Construct with its own, empty notebook. No figure until `show` |
| `isvalidView()` | Is the figure up? |
| `listenTo(controller)` | Subscribe to an `AcqController`'s `BlockReady`, **and adopt its session's notebook** (`useNotes`). An empty or invalid controller just unsubscribes |
| `useNotes(store)` | Show an external `SessionNotes` instead of this organizer's own; sets `NotesOwned = false` and re-points the existing notes view |
| `stopListening()` | Unsubscribe (keeps the traces and the notebook) |
| `addBlock(block)` | Add a finalized `mabr.data.Block`'s mean sweep, with its clean sweeps for the band |
| `addTrace(data,time,label,stimID,sweeps)` | Add a raw waveform. `sweeps` (`[nSamples x nSweeps]`) is optional; anything not one row per sample is dropped rather than banded |
| `clear()` / `show()` / `refresh()` | Remove every trace / build-and-raise / redraw keeping the axis limits |
| `select(idx,extend)` / `selectedIndices()` / `targetIndices()` | Selection |
| `scaleTraces(factor,idx)` / `resetGain(idx)` | Amplitude (gain clamped to `[1e-4 1e4]`) |
| `setSpacing(spacing)` / `restack()` | Layout |
| `moveTrace(idx,delta)` / `removeTraces(idx)` / `toggleVisible(idx)` | Order and visibility |
| `markPeaks(idx)` / `clearMarkers(idx)` | Quick marking (`mabr.metrics.find_peaks`) |
| `setErrorBand(mode,conf)` | Pick the band and, optionally, its level in one call, then say on the status line how many traces could carry it |
| `showNotes()` | Open (or raise) the notebook — the menu/keyboard route to what the toolbar button does |
| `inspectTrace(idx)` | Open one trace in the inspector; returns the `TraceInspector` (empty if refused) |
| `saveView(file)` / `loadView(file)` | `.torg` round-trip; with no `file`, a file dialog |

> 💡 **`targetIndices()` is the selection, or *everything* when nothing is selected.** So
> "make them bigger" works before you have picked anything — which is what you actually
> want from a stack of traces you have just opened.

`addBlock` uses `Block.ADC.SweepMean`, which averages **only the sweeps that survived
artifact rejection** — so a trace here never carries a sweep the acquisition threw out —
and `ADC.CleanSweepData` for the band, so the band describes the same sweeps. A block
whose every sweep was rejected has no mean to draw; it is **skipped with a logged
message** rather than stacked as an invisible trace.

## Three routes to every command

The menu bar, the right-click context menu, and the keyboard. The menu bar and the context
menu are built from **one `menuSpec`** (Amplitude · Spacing · Traces · Band · Peaks ·
File), so they cannot drift apart, and nothing is discoverable only by memorization.

The toolbar is a fourth route but never the *only* one: every action on it is also in the
menu bar. Each button draws a glyph through
[[mabr.ui.Icon|mabr.ui.Icon-Class-Reference]] so its meaning is readable without hovering:
larger / smaller amplitude, wider / tighter spacing, mark peaks, inspect, session notes,
save, load, remove all, and keyboard help.

> 💡 **Menus use `'Label'`/`'Callback'`, not the newer `'Text'`/`'MenuSelectedFcn'`.** Both
> work everywhere; these also work on the older floor.

## Keyboard

Press **F1** in the figure for this list.

| Key | Action |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | Amplitude larger / smaller |
| <kbd>Shift</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd> | Spacing wider / narrower |
| <kbd>Ctrl</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd> | Move selected trace up / down the stack |
| <kbd>0</kbd> | Reset amplitude to 1× |
| <kbd>n</kbd> | Toggle per-trace vs. common normalization |
| <kbd>r</kbd> | Restack evenly in current visual order |
| <kbd>a</kbd> / <kbd>Esc</kbd> | Select all / none |
| <kbd>l</kbd> | Toggle stimulus ID labels |
| <kbd>p</kbd> / <kbd>c</kbd> | Mark peaks / clear markers |
| <kbd>b</kbd> | Cycle the error band (none → SD → SEM → CI → bootstrap) |
| <kbd>i</kbd> | Inspect the selected trace (or double-click it) |
| <kbd>h</kbd> / <kbd>Delete</kbd> | Hide / remove selected traces |
| <kbd>Ctrl</kbd>+<kbd>N</kbd> | Session notes |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> / <kbd>Ctrl</kbd>+<kbd>O</kbd> | Save / load the view |
| <kbd>F1</kbd> | The shortcut list |

Amplitude commands act on the selection, or on every trace when nothing is selected. Click
a trace (or its label) to select it; shift- or ctrl-click to extend; drag it vertically to
reposition it.

## Live during a run

`listenTo(controller)` subscribes to `BlockReady`, so a view left open during a run **gains
a trace as each block is finalized** instead of only when the organizer is reopened. The
figure is not raised when one lands (only `drawnow limitrate`), so it cannot steal focus
from the operator watching the live view.

> 🔑 **Only one controller is tracked at a time.** Calling `listenTo` again re-points the
> listener rather than stacking a second one, so re-opening the organizer — or rebuilding
> the controller — cannot duplicate traces. That is also why `mabr.ui.App`'s toolbar button
> is a **pure raise** once the organizer exists: it backfills from the `Session` only when
> building one from scratch, so pressing it cannot discard a loaded `.torg` view.

With the App's **Settings ▸ Send blocks to trace organizer** off, the App detaches any
open organizer with `listenTo([])` — it keeps the traces it has — and a newly opened one
starts empty.

`onBlockReady` is wrapped in a `try`: it fires on the acquisition path, and a plotting
error must never propagate back into the controller mid-schedule.

## One notebook, not two

The organizer's notepad toolbar button, **File ▸ Session notes…** and
<kbd>Ctrl</kbd>+<kbd>N</kbd> all open a [[mabr.ui.Notes|mabr.ui.Notes-Class-Reference]]
view (named `Traces`) over `Notes`.

- A **standalone** organizer — one opened to read a `.torg` back — keeps its own notebook
  (`NotesOwned = true`), and the notes in a loaded file are the ones it shows.
- **`listenTo` adopts the running session's notebook** through `useNotes`
  (`controller.Session.Notes`), so the notes button here and the one on the main window
  are two views of **one** log, not two logs nobody would think to reconcile. A controller
  with no session notebook leaves the organizer on its own.

There is exactly one notes view per organizer (`ensureNotesView`), built on first need and
kept across figure rebuilds; `useNotes` re-points it with `Notes.setStore` rather than
rebuilding it, so the toolbar button never opens a deleted view.

> ⚠️ **`loadView` will not overwrite a live session's notebook.** When `NotesOwned` is
> false, a `.torg`'s notes are **not** adopted and the status line says so ("Loaded, but
> the view's N note(s) were not adopted — this organizer is showing the current session's
> notes"). A view is loaded to look at old data; the operator is still writing in the
> current notebook.

## Error bands

Every mean trace can carry a shaded band behind it, in its own colour, computed from the
sweeps the mean was taken over by `mabr.metrics.band_edges`:

| `ErrorBand` | Band menu | Meaning |
|---|---|---|
| `'none'` | None | No band |
| `'std'` | ± 1 SD | Spread of a single sweep |
| `'sem'` | ± 1 SEM | Uncertainty of the mean |
| `'ci'` | 90% / 95% / 99% confidence | t-based confidence interval of the mean, at `ConfidenceLevel` |
| `'boot'` | Bootstrap interval | Percentile bootstrap interval of the mean (`BootReps` resamples, fixed seed), at `ConfidenceLevel` — the one that can be asymmetric |

- The band's offsets are **computed once per change of statistic** (`computeBands`) and
  cached on each trace (`Trace.setBand`), not per redraw — which is what keeps a bootstrap
  band affordable in a view that gains a trace every block.
- The band is deliberately left **out of the shared normalization**: an SD band is many
  times the mean it describes, and folding it into the scale would flatten the series it
  was switched on to help read. Use the spacing controls if bands crowd each other.
- A trace with no stored sweeps (added by `addTrace` without them, or loaded from a
  pre-version-4 `.torg`) simply carries no band, and `setErrorBand` says how many of the
  traces could be banded.
- A band that fails to compute is dropped with a logged message; it never costs the trace.

## Double-click to measure

Double-clicking a trace (or <kbd>i</kbd>, or **Peaks ▸ Inspect trace…**, or the
magnifying-glass button) opens it in
[[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]].

The reason is a genuine conflict: the stack normalizes every trace to **one shared scale**,
which is exactly what a level series needs and exactly what a measurement cannot use. So
latencies are picked over there and come back through `Trace.setMarkers`; on **Apply &
Close** the inspector calls back (`onInspectorApplied`) and the organizer redraws.

Three details:

- **`onTraceClick` branches on `SelectionType == 'open'` and disarms the drag** the first
  click of the pair armed — otherwise the trace follows the mouse while the inspector
  opens.
- **One inspector at a time.** Re-opening on the same trace raises the window rather than
  discarding the peaks placed in it; opening on a different trace closes the old one
  first. A trace with fewer than three samples is refused with a status line.
- **`pruneInspector` closes the inspector when the trace it was editing is removed**
  (`removeTraces`, `clear`) — otherwise the window sits there editing a deleted handle.

## Saving a view

`saveView` writes a `.torg` file (a MAT-file holding one `View` struct) with the waveforms
**plus the complete display state** — gains, offsets, order, colours, markers, spacing,
normalization mode, axis limits, the error-band settings, and the notebook — so `loadView`
reproduces the view exactly as it was saved.

| File | Holds |
|---|---|
| Version 1 | An `S` array: waveform, label, colour, offset only |
| `View` struct, `Version` 2 | The display state and each trace's `toStruct` (markers included) |
| `Version` 3 | adds `View.Notes` — the notebook, whole (`SessionNotes.toStruct`), so a `.torg` mailed to a collaborator carries what was happening while the traces were acquired |
| `Version` 4 (current) | adds `View.ErrorBand` / `ConfidenceLevel` / `BootReps`, and each trace's `Sweeps`, so the statistic can still be changed after a load |

Older files simply lack the newer fields and load as before: `loadView` reads every
optional field with `isfield`, and restores the band settings inside a `try` so a file
edited by hand cannot stop a view from loading.

Markers are stored as **sample indices**, so they survive rescaling, restacking, and the
round-trip. Same MAT-file-with-a-distinctive-extension convention as `.abr` / `.stimlog` /
`.mabrcfg` (see [[Data Model and File Formats]]).

## Usage

```matlab
org = mabr.ui.TraceOrganizer();
org.listenTo(controller);        % traces appear as blocks complete; shares the notebook
org.show();

org.addBlock(blk);               % or add one by hand
tr = org.addTrace(y, t, '8 kHz 60 dB', 'pip_8k_60', sweeps);

org.NormalizeEach = false;
org.setSpacing(1.5);
org.restack();

org.select([1 3], true);
org.scaleTraces(2);

org.setErrorBand('ci', 0.99);    % 99% t-interval behind every mean
org.showNotes();

insp = org.inspectTrace(1);      % measure wave latencies
org.saveView('D:\data\M42\overview.torg');
```

Covered by `tests/verify_trace_organizer.m` — no hardware.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.Trace|mabr.ui.Trace-Class-Reference]] — one waveform in the stack, and its band
- [[mabr.ui.TraceInspector|mabr.ui.TraceInspector-Class-Reference]] — where latencies are actually picked
- [[mabr.ui.Marker|mabr.ui.Marker-Class-Reference]] — the marker it draws
- [[mabr.ui.Notes|mabr.ui.Notes-Class-Reference]] and [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — the notebook
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — the `BlockReady` source
- [[mabr.metrics|mabr.metrics-Class-Reference]] — `band_edges`, `find_peaks`
- [[mabr.ui functions|mabr.ui-Functions-Class-Reference]] — `hideAxesToolbar`
- [[Data Model and File Formats]] — the `.torg` file
- [[Viewing Your Data]]
