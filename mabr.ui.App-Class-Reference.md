# `mabr.ui.App` Class Reference

Member-by-member reference for the main acquisition window:
[+mabr/+ui/App.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/App.m).

For the operator's walkthrough, read [[The Main Window]] and [[Running an Experiment]].

## Table of contents

- [Class diagram](#class-diagram)
- [The view, and nothing else](#the-view-and-nothing-else)
- [Window layout](#window-layout)
- [Constant properties](#constant-properties)
- [Public properties](#public-properties)
- [Public methods](#public-methods)
- [Menus](#menus)
- [Toolbar](#toolbar)
- [Which windows open at Start](#which-windows-open-at-start)
- [Live controls vs. config controls](#live-controls-vs-config-controls)
- [The controller: `ensureController`](#the-controller-ensurecontroller)
- [Start and Preview are one code path](#start-and-preview-are-one-code-path)
- [The sample rate is a setting](#the-sample-rate-is-a-setting)
- [Test Mode and stimulation-only change what the window is](#test-mode-and-stimulation-only-change-what-the-window-is)
- [Configuration files and session recall](#configuration-files-and-session-recall)
- [Preferences the window keeps](#preferences-the-window-keeps)
- [Key private methods](#key-private-methods)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member (constants here), `#` a private one.

```mermaid
classDiagram
    class App {
        <<handle>>
        +DefaultRateHz = 21.1$
        +LabelWidth = 82$
        +StrategyItems$
        +StrategyPickSentinel$
        +InstanceTag = 'MABR_App_Instance'$
        +Config
        +Controller
        +Stimuli
        +Reps
        +RecentConfigs
        +Artifacts
        +Filters
        +Audio
        +Views
        +Notes
        +NotesView
        +LivePlot
        +MetricPlots
        +TraceOrg
        +StimViewer
        +ProgressMon
        +TestRunner
        +Listeners
        #PlanIntermixed = true
        #Previewing
        #StimOnlyRun
        #TestRun
        +App()
        +delete()
        +windows()
        +bringToFront()
        #ensureController()
        #buildSchedule()
        #onStart(preview)
        #openViewers()
        #captureConfiguration()
        #applyConfiguration(cfg)
        #saveLastSession()
        #restoreLastSession()
        #applySampleRate()
        #retuneStimuli()
        #applyAudioSettings(s)
        #syncAcquisitionEnables()
    }

    App --> AcqController : owns, reuses across Start
    App --> StimulusSet : Stimuli
    App --> ArtifactPolicy : live control
    App --> FilterPolicy : live control
    App --> AudioSettings : CONFIG control
    App --> ViewPolicy : Views
    App --> SessionNotes : Notes, handed to the Session
    App --> LivePlot
    App --> MetricPlot : array, not a singleton
    App --> TraceOrganizer
    App --> StimulusViewer
    App --> ProgressMonitor
    App --> TestRunner
    App ..> Schedule : buildSchedule()
    App ..> CalibrationAdapter : Settings > Calibration
    App ..> StimgenLogSink : installed at startup
    App ..> WindowPos : every window's position
```

Event flow, both directions:

```mermaid
flowchart LR
    U["operator"] --> APP[App]
    APP -->|start / pause / stopBlock / abort / repeatLastBlock| AC[AcqController]
    AC -->|StateChanged| APP
    AC -->|MetricsUpdated| APP
    AC -->|BlockReady| APP
    AC -->|BlockSaved| APP
    AC -->|AlignmentChecked| APP
    AC -->|ScheduleComplete| APP
    AC -->|BlockReady| ORG[TraceOrganizer]
    AC -->|MetricsUpdated| PM[ProgressMonitor]
    AC -->|BlockReady, liveSnapshot| MP[MetricPlot]
    AC --> LP[LivePlot]
```

## The view, and nothing else

A programmatic `uifigure` app that replaces `abr.ControlPanel`. It owns a
[[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] and translates button presses
into controller actions and controller events into UI updates. **There is no global state
and no busy-wait**: the controller is entirely event-driven, and this view just listens.

Launch with `MABR` from the command window, or `mabr.ui.App` directly.

> 💡 **Only one window at a time.** A second would fight the first over the same ASIO
> device (the worker holds it open for the run) and over the same MATLAB prefs. The guard
> finds the figure via `InstanceTag`, **not** a stored handle — a stale reference could
> otherwise mask a window the user already closed — raises it, and throws
> `mabr:ui:App:alreadyOpen`.

The constructor, in order: loads `Audio` from prefs and builds `Config` **from it** (the rate
is a setting); verifies toolboxes; loads `Artifacts`, `Filters` and `Views` from prefs;
installs the stimgen log sink when the submodule is present; reads the recent-configurations
list; builds the notebook (`Notes`, its `ContextFcn` pointed at the controller's
`noteContext` through the App); builds the window; and **last**, once every control exists,
`restoreLastSession`. Nothing but the main window opens at launch.

The layout code lives in `createComponents` and is treated as generated; the wiring lives in
the callbacks and event handlers.

## Window layout

Five titled panels, all built from one `panelGrid` helper and a shared `LabelWidth`, so the
fields align along one edge down the whole window.

```mermaid
flowchart TB
    S["Session — Subject ID, Output (+ Browse…)"]
    ST["Stimulus — Bank label · Design… / Load bank… / Demo"]
    P["Presentation — Strategy, Repetitions (+ Per stimulus…), ISI / Rate,<br/>Random + [min max] ms, overlap warning, plan summary"]
    A["Acquisition — Advance (+ r threshold), Artifacts (+ threshold),<br/>Repeat sweeps lost to artifact, Filters (summary + Filters…)"]
    R["Run — lamp, state, Sweeps, r, rejected ·<br/>Start / Preview / Repeat / Pause / Advance / Abort"]
    S --> ST --> P --> A --> R
```

`Grid.RowHeight` is `{96, 60, 196, 150, '1x', 96, 22}` — the fifth row is a spacer that keeps
the run controls pinned to the bottom, the last is the status line.

> ⚠️ **Panels carry explicit pixel heights.** `'fit'` does not see through a `uipanel` to
> its nested grid, so adding a row to a panel means bumping its height in `Grid.RowHeight`.

Rows worth knowing about:

- **The artifact controls share one threshold field** between the voltage and RMS criteria —
  they are alternatives. `syncArtifactFields` swaps the value and its display-format caption
  on a mode change, so each criterion keeps its own number.
- **The Filters row is a one-line summary plus a button.** Three independent filters need
  eight controls and a response plot, which is a window
  ([[mabr.ui.FilterDialog|mabr.ui.FilterDialog-Class-Reference]]), not a panel row.
- **The ISI row is followed by Random and `[min max]` ms**, `Schedule.ISIMode`/`ISIRange`.
  The two settings are alternatives, so `syncISIFields` greys whichever is not in force.
  `isiSeconds` returns `[mn, av]` — the minimum (for the overlap warning) and the mean (for
  duration estimates) — so those two questions cannot be confused.
- **The Run panel's "Advance" button** is `onStopBlock` → `AcqController.stopBlock()`.

## Constant properties

| Property | Value |
|---|---|
| `DefaultRateHz` | `21.1` Hz |
| `LabelWidth` | `82` px — the shared label-column width |
| `StrategyItems` | Display names for the **five built-in** `Schedule.Strategies`, in order (the dropdown carries the canonical names as `ItemsData`). `'custom'` is not here — its item is named after the resolved function |
| `StrategyPickSentinel` | `'__mabr_choose_strategy__'` — the `ItemsData` of the "Custom function…" item, distinguishable from an already-resolved `'custom'` |
| `InstanceTag` | `'MABR_App_Instance'` — the single-instance guard |

## Public properties

All `SetAccess = private`.

| Property | Type | Role |
|---|---|---|
| `Config` | `mabr.Config` | Built from `Audio.config()`; replaced (never mutated) when the sample rate changes |
| `Controller` | `mabr.ui.AcqController` | Empty until the first Start; see [`ensureController`](#the-controller-ensurecontroller) |
| `Stimuli` | `mabr.stim.StimulusSet` | The loaded bank |
| `Reps` | `(1,:) double` | Per-stimulus repetition counts — **the GUI owns these**, not the stimulus package |
| `RecentConfigs` | `(1,:) cell` | Most-recent-first, capped at 9, pref `MABR`/`RecentConfigFiles` |
| `Artifacts` | `mabr.ArtifactPolicy` | Live control |
| `Filters` | `mabr.FilterPolicy` | Live control |
| `Audio` | `mabr.AudioSettings` | **Config** control |
| `Views` | `mabr.ViewPolicy` | Which windows open at Start; in neither control list |
| `Notes` | `mabr.data.SessionNotes` | The rig notebook — built in the constructor (never a property default, which would share one store across Apps), handed to each controller's `Session` |
| `NotesView` | `mabr.ui.Notes` | The notebook's toolbar-button view |
| `LivePlot` | `mabr.ui.LivePlot` | |
| `MetricPlots` | `mabr.ui.MetricPlot` array | Every open online-analysis window — held only to re-attach them to a rebuilt controller and delete them with the App |
| `TraceOrg` | `mabr.ui.TraceOrganizer` | |
| `StimViewer` | `mabr.ui.StimulusViewer` | |
| `ProgressMon` | `mabr.ui.ProgressMonitor` | |
| `TestRunner` | `mabr.ui.TestRunner` | |
| `Listeners` | | Controller event listeners |

Private state that is a decision rather than bookkeeping:

| Property | Role |
|---|---|
| `PlanIntermixed` | Whether the last plan that actually **built** intermixes its runs (`refreshPlan` records `summary().intermixed`). Consulted only for `'custom'`, where the name cannot answer. Default `true` — the conservative answer for early stop |
| `Previewing`, `StimOnlyRun`, `TestRun` | Snapshots taken at Start, so the Run panel describes the **run**, not whatever the settings say now |
| `AcqPanel`, `AcqPanelFG` | The Acquisition panel and its theme title colour, captured at build time |
| `ArtifactCount`, `LiveArtifacts`, `StimLogsWritten` | Readout tallies for the schedule in flight |
| `CustomAdvanceFcn/Name/File`, `CustomStrategyFcn/Name/File` | A resolved custom criterion / strategy — saved **by file** in a configuration |

## Public methods

| Method | What it does |
|---|---|
| `App()` | Build and show the window (see above). With no output argument the handle is cleared |
| `delete()` | Remember viewer and main-window positions, `saveLastSession`, delete listeners, notebook view, controller, every viewer and the figure — then, **last**, `mabr.shutdownPool()` if **Shut down parallel pool on exit** is on |
| `windows()` | Every MABR window currently open, **main window last**: the viewers from the App's own handles in toolbar order, then a `findall` sweep for any other figure whose Tag or Name starts with `MABR` (a `TraceInspector`, a popped-out notebook, an analysis window's static copy) |
| `n = bringToFront()` | Raise every window from `windows()`, restoring a minimized one first (since `figure()` alone does not un-minimize), main window last so focus returns to it. Returns how many were raised |

## Menus

| Menu | Items |
|---|---|
| **File** | Save Configuration… · Load Configuration… · Recent Configurations ▸ |
| **Settings** | Audio Device (ASIO)… · Calibration… · ── · Background compute workers ✓ · Shut down parallel pool on exit ✓ · Send blocks to trace organizer ✓ · ── · Windows to open at Start ▸ · Restore settings from last session ✓ |
| **Help** | MABR Wiki · About Test Mode… · ── · Verification Tests… |

| Item | Behaviour |
|---|---|
| **Audio Device (ASIO)…** | Opens [[mabr.ui.AudioSettingsDialog\|mabr.ui.AudioSettingsDialog-Class-Reference]] with `applyAudioSettings` as its `applyFcn`, so each **Commit** is applied while the dialog stays open |
| **Calibration…** | Opens stimgen's own `CalibrationGui` over a [[mabr.stim.CalibrationAdapter\|mabr.stim.CalibrationAdapter-Class-Reference]] — stimgen owns calibration, MABR owns the rig. Refused without the submodule or in Test Mode |
| **Background compute workers** | Pref `MABR`/`ComputeWorker`, default on. Takes effect at the next Start, because it decides the pool's size (`mabr.pool(3)` vs `mabr.pool(1)`) |
| **Shut down parallel pool on exit** | Pref `MABR`/`ShutdownPool`, default on. Acts only in `delete`, after every worker has been killed and waited for, and `mabr.shutdownPool` leaves a busy pool alone |
| **Send blocks to trace organizer** | Pref `MABR`/`TraceTransfer`, default on. Takes effect **at once**: `bindTraceOrg` attaches or detaches an open organizer. Off ⇒ the organizer is left out of Start and opens empty (to load a `.torg`) |
| **Windows to open at Start ▸** | One tick per `mabr.ViewPolicy.names()` window, labelled by `ViewPolicy.labels()`: Live plot, Online analysis, Trace organizer, Stimulus viewer, Progress monitor, Session notes. Opens and closes nothing now — it says what the *next* Start does |
| **Restore settings from last session** | Pref `MABR`/`RestoreSession`, default on. Takes effect at the next launch |
| **About Test Mode…** | Opens the wiki's [[Test Mode]] page (`mabr.ui.wikiURL('Test-Mode')`) |
| **Verification Tests…** | Opens (or raises) [[mabr.ui.TestRunner\|mabr.ui.TestRunner-Class-Reference]]. A config control for a blunt reason: the suite builds its own engine, worker and pool |

**Recent Configurations** lists the last nine files saved or loaded, numbered, titled with
the file name (the full path is the tooltip). A file that has vanished is dropped with a
status line rather than an error.

## Toolbar

A `uitoolbar` of pictogram glyphs, all drawn through
[[mabr.ui.Icon|mabr.ui.Icon-Class-Reference]]. **Never disabled** (except the two viewers
below that have nothing to show without a recording) — raising a window or writing a note is
safe in any state, and the states worth it are the busy ones.

| Glyph | Action |
|---|---|
| `live` — one trace on axes | Open / raise the live plot (disabled under stimulation-only) |
| `metrics` — three rising points on axes | Open **another** online-analysis window every press (disabled under stimulation-only) |
| `traces` — a stack of traces | Open / raise the trace organizer |
| `stim` — a loudspeaker | Open / raise the stimulus viewer |
| `progress` — three part-filled bars | Open / raise the progress monitor |
| a ruled notepad | The session notebook (`mabr.ui.Notes.toolbarButton`) |
| `front` — three cascaded windows | `bringToFront()` — every MABR window |
| `pin` — a pushpin (toggle) | Keep the main window on top (`WindowStyle = 'alwaysontop'`, pref `MABR`/`AlwaysOnTop`) |
| `help` — a question mark | The wiki |

- **Trace organizer: a pure raise once it exists.** Only a freshly built organizer is
  backfilled from `Session.Blocks`, since it keeps itself current through `BlockReady`
  afterwards; re-running the backfill would discard a loaded `.torg`. Every open adopts the
  App's notebook (`useNotes`).
- **Stimulus viewer: on demand.** It inspects what is about to be played. `adoptStimuli`
  pushes a newly loaded bank into an open one; a plain raise does not re-push, so the user's
  selection survives.
- **Analysis: not a singleton.** Each window cascades 28 px past the last from the remembered
  position (clamped onto the screen). `closeMetricPlot` remembers a position only when the
  window closing is the **last** one — storing a cascaded offset would walk the origin
  across the screen a little further every session.
- **Progress monitor**: restored to its remembered spot with no minimum height, then
  `fitToView()` — the spot is the user's, the height is the view's.
- **Live plot**: minimum size `[740 440]`; `NewAnalysisFcn` is pointed at `onMetricPlot`, so
  the live view's **Analysis…** button and the toolbar button are one action.

## Which windows open at Start

`openViewers` (called from `onStart`) walks `Views`:

- builds **only** windows that are absent, and never raises one already up;
- skips the trace organizer unless **Send blocks to trace organizer** is on — nothing would
  arrive in it;
- opens an analysis window only when **none** is open (a new one per Start would stack a
  session's worth);
- pops the notebook out if asked and it is not already open;
- hands focus back to the main window if it opened anything.

`liveView()` then hands the controller the open live plot or an **empty** `LivePlot` — which
is what a rig that has switched the live view off at Start passes, and costs the controller
nothing but a plot. A **stimulation-only** schedule ignores `Views` entirely: it opens the
progress monitor alone.

## Live controls vs. config controls

| | `liveControls` | `configControls` |
|---|---|---|
| Contains | Artifact mode / threshold / repeat, the Filters button, Repeat | Subject, Output, Browse, bank buttons, Strategy, Reps (+ Per stimulus…), Advance + threshold, all five ISI controls, Audio Device…, Calibration…, Background compute workers, Verification Tests…, Load Configuration…, Recent Configurations |
| While a schedule runs | **stay enabled** | locked |
| Why | Artifact rejection is judged at finalization and display filtering only decides what a plot is drawn from | The worker's device is already open on what Start handed it; a bank, ISI or pool-size change would replace the plan (or the pool) underneath a running schedule |

In **neither** list, so clickable mid-schedule: **Save Configuration** (a snapshot changes
nothing), **Shut down parallel pool on exit**, **Send blocks to trace organizer**, **Windows
to open at Start**, **Restore settings from last session** — none of them touches the rig or
the pool while a schedule runs — and the whole toolbar.

`transport(running)` re-derives both sets in both directions, because `setBusy` kills
everything on the way in. It routes the live controls through `syncAcquisitionEnables` (so a
stimulation-only run does not get them back), re-derives Repeat (`syncRepeatEnable`, since
`canRepeat` flips mid-schedule), the Design button (off without the submodule), and at Idle
the Advance pair and the ISI pair, since `configControls` switched them on wholesale.

## The controller: `ensureController`

One `AcqController` is **reused** across Start clicks, and rebuilt only when one of the
things it captured at construction differs:

| Rebuild when this differs | Why |
|---|---|
| `Audio.Testing` | Test Mode is baked into the worker at `parfeval` time |
| `computeEnabled()` vs `Controller.UsingCompute` | It decides the pool's size |
| `Config.DACSampleRate` | The controller's `Config` is fixed at construction, and every rate it reasons with comes off that copy |

Stimulation-only does **not** force a rebuild — it rides per block — so a reused worker is
just re-labelled (`Engine.setRole(AcqController.workerRole(...))`).

A rebuild deletes the old controller, sizes the pool with `mabr.pool(1 + 2*useCompute)`
**before** the first worker launches (a pool that cannot be resized costs the compute
workers for the session, never the acquisition), constructs the controller with the status
line as its progress callback, and subscribes to `StateChanged`, `MetricsUpdated`,
`BlockReady`, `BlockSaved`, `AlignmentChecked` and `ScheduleComplete`. Then, in this order:
`bindNotes` (so the Session carries the App's notebook **before** an organizer adopts it),
`bindTraceOrg`, `bindProgress`, re-`attach` every open analysis window, and
`waitUntilReady(120)`.

## Start and Preview are one code path

`onStart(preview)`. Preview hands the controller a `Session` with an **empty
`OutputPath`**, which is already finalization's record-without-saving route — blocks are
still acquired, finalized, counted for artifacts, and pushed to the viewers through
`BlockReady` while nothing reaches disk. The output folder does not join the remembered
history, and the notebook gets no crash journal (`applyNotesJournal`).

`onStart` captures `Previewing`/`StimOnlyRun`/`TestRun`, `setBusy`, `ensureController`,
fills the Session, `setStimuli`, rebuilds the controller's `Schedule` from the GUI settings
(strategy + `StrategyFcn`, reps, ISI/`ISIRange`/`ISIMode`, device and channels,
`StimulationOnly = Audio.isStimulationOnly()`), sets the advance criterion, `Artifacts`,
`Filters`, and `AmplifierGain = Audio.recordingGain()` (1 in Test Mode), opens the viewers,
`bindProgress`, **`saveLastSession`**, and `Controller.start()`. A failure unlocks the
window and reports on the status line.

`buildSchedule` is the **single place** the GUI's settings become a `Schedule` for the
plan-summary preview (`refreshPlan`), and `onStart` applies exactly the same fields.

## The sample rate is a setting

The rate lives in `Audio.SampleRate`; `Config` is derived from it.

| Method | What it does |
|---|---|
| `applySampleRate()` | Rebuild `Config` from `Audio.config()` if the rate differs; returns whether it changed. `Config` is immutable — a new one is handed out, never mutated |
| `retuneStimuli()` | Bring the bank onto `Config`'s rate: `demo` rebuilds, a `file`/`stimgen` bank reloads from its `Source.File` (re-synthesized from parameters), per-stimulus reps carried across **by ID**. A bank with no reloadable source is left alone, the bank label turns red (`… kHz ≠ device … kHz`), and a warning is returned — silently resampling a calibrated bank is worse than asking for it again |
| `applyAudioSettings(s)` | One **Commit** from the audio dialog: adopt and persist `s`, `applySampleRate` → `retuneStimuli` if changed, `syncAcquisitionEnables`, a status line (saying the worker restarts at the next Start on a rate change), and a `drawnow` because the dialog is modal and still open |

## Test Mode and stimulation-only change what the window is

`setRunTitle` picks **one** banner for the Run panel while a run is in flight, strongest first:

| Snapshot | Run panel title |
|---|---|
| `TestRun` | `Run — TEST MODE (recording the stimulus, not a subject)` |
| `StimOnlyRun` | `Run — STIMULATION ONLY (no recording)` |
| `Previewing` | `Run — PREVIEW (nothing is saved)` |

Test Mode outranks the others because it is the only one whose files look exactly like data.
`onAlignment` puts a **misaligned** verdict on the status line in any mode, and an aligned one
only in Test Mode (on a rig, the same line every run would be noise). `onScheduleComplete`
says what the files are: Test Mode `.abr` files hold the stimulus.

Under stimulation-only the **entire Acquisition panel is disabled**. `syncAcquisitionEnables`
is the one place that decides it:

```mermaid
flowchart TB
    SAE["syncAcquisitionEnables"] --> T["title: 'Acquisition — n/a (STIMULATION ONLY)'"]
    SAE --> TB["live + metrics toolbar tools off"]
    SAE --> A["syncAdvanceEnables (only when not running)"]
    SAE --> B["syncArtifactFields"]
    SAE --> C["syncFilterFields"]
    SAE --> D["final sweep: every control in the panel off,<br/>title greyed — labels included"]
```

The three `sync*` functions speak only for their own **fields**, which would leave the labels
black and the header bold — a panel that reads as live. So a final sweep disables the panel as
a unit (greying the title against `AcqPanelFG`), and runs **last** because it must win. Coming
back out, only the labels are re-derived, so every control keeps the verdict its `sync*` call
reached. The panel's own `Enable` is unused: `uipanel` only gained one after R2021b.

It is called at construction, from `transport()`, from `applyAudioSettings` (so the panel
greys while the dialog is still open), and at the end of `applyConfiguration`.

In that mode `onStart` also hands the controller an empty `LivePlot`, opens the progress monitor
and gives focus back to the main window, and `setRunReadout` turns the Run panel's
`Sweeps:` / `r =` readouts into `Run k/N` / `no recording`, from `onState` — no live timer runs
to fire `onMetrics`.

## Configuration files and session recall

**File ▸ Save/Load Configuration…** writes and reads a `.mabrcfg` file (a MAT-file holding one
`MABRConfig` variable).

> 🔑 **A configuration is not a preference.** Each policy's `loadPrefs`/`savePrefs` is "last
> used", per rig, invisible. A configuration is a deliberately named, reloadable point — for
> switching protocols on one rig.

`captureConfiguration` writes **plain structs, never classdef objects**, so a file saved by one
version keeps loading after a class gains or loses a property:

| `cfg` field | Content |
|---|---|
| `FormatVersion`, `Saved` | `1`, a `datetime` |
| `Subject`, `OutputPath` | The two Session fields |
| `StimulusSource` | `Stimuli.Source` (provenance: `Kind`, `File`, …) |
| `Reps` | Struct array `ID` / `Count` |
| `Strategy`, `StrategyCustomFile`, `StrategyCustomName` | `strategySetting()` (never the picker sentinel) and a custom strategy's file |
| `Advance`, `CorrThreshold`, `AdvanceCustomFile`, `AdvanceCustomName` | The advance criterion; a custom one by file |
| `ISIRandom`, `ISI_ms`, `ISIMin_ms`, `ISIMax_ms` | Timing |
| `Artifacts`, `Filters`, `Audio` | Each policy's `toStruct()` |
| `Views` | `ViewPolicy.toStruct()` |
| `LiveView` | The open live view's `displaySettings()`, else `LivePlot.loadDefaults()` |
| `Analysis` | `MetricPlot.loadDefaults()` — each analysis window writes its own look there, so there is no one window to ask |
| `WindowPos` | `WindowPos.snapshot()`, taken **after** `rememberViewerPositions`, so it is the layout on screen |

`applyConfiguration` restores defensively field by field and **returns a warning string**
rather than calling `setStatus` (the caller's final status would overwrite it). The order is
load-bearing:

1. Subject and Output.
2. **`Audio` before the bank**, then `applySampleRate` — the bank reloads at `Config`'s rate.
3. `applyConfigStimuli`: reload the bank by provenance (`demo`, or `Source.File`); a bank with
   no reloadable file (built live in the designer, or moved) leaves the current one alone and
   warns. Repetitions are matched back **by ID, not position**. Then `retuneStimuli` as a
   safety net.
4. `applyConfigCustomStrategy` (re-resolve and `validate` the file, restore its item), then
   `Strategy`, then `refreshPlan` — so `PlanIntermixed` is current before the next step asks.
5. `applyConfigCustomAdvance`, `syncAdvanceEnables`, and only then `Advance`: an intermixed
   strategy **always wins** over a saved Correlation Threshold.
6. ISI fields, `Artifacts`, `Filters`, `Views` (+ pref + menu ticks).
7. `LiveView` into the pref **and** the open live view; `Analysis` into the pref only (an open
   analysis window's look is its own); `WindowPos` through `applyWindowPositions`, which also
   moves the windows already open (`WindowPos.place`).
8. **Last**, `syncAcquisitionEnables` — the restored `Audio` may have entered stimulation-only
   after the blocks above re-enabled their controls.

### Session recall: the same snapshot, no file

| Method | When | What |
|---|---|---|
| `saveLastSession()` | At **Start** and in `delete` | `setpref('MABR','LastSession',captureConfiguration())` — always, whether or not recall is on, so switching it on later has something to restore. Guarded |
| `restoreLastSession()` | Last in the constructor | If **Restore settings from last session** is on, `applyConfiguration` the pref, guarded end to end; the status line says settings were restored (plus any warning) |

Saving at Start as well as at close is what makes the recall survive a MATLAB that never
closes cleanly.

## Preferences the window keeps

All in the `MABR` pref group — each new setting persists both here and in
`captureConfiguration`.

| Pref | Set by |
|---|---|
| `LastSession` | `saveLastSession` |
| `RecentConfigFiles` | `addRecentConfig` / `removeRecentConfig` |
| `History_Subject`, `History_Output` | The editable dropdowns' ten most recent values |
| `ComputeWorker`, `ShutdownPool`, `TraceTransfer`, `RestoreSession` | The four checkable Settings items (all default on) |
| `AlwaysOnTop` | The pin |
| `WindowPos_<name>` | [[mabr.ui.WindowPos\|mabr.ui.WindowPos-Class-Reference]] — `MABR`, `LivePlot`, `MetricPlot`, `TraceOrganizer`, `StimulusViewer`, `ProgressMonitor` |

`Artifacts`, `Filters`, `Audio` and `Views` persist through their own classes' `savePrefs`.

## Key private methods

| Method | What it does |
|---|---|
| `ensureController` | Reuse or rebuild the controller — see above |
| `buildSchedule` | GUI settings → `Schedule`, for the plan preview |
| `refreshPlan` | The plan summary line; records `PlanIntermixed` |
| `onStart(preview)` | Start and Preview |
| `openViewers` / `liveView` | Start-time windows; the live plot to hand the controller (or empty) |
| `onMetricPlot` / `closeMetricPlot` / `pruneMetricPlots` | The analysis-window array |
| `bindNotes` / `applyNotesJournal` | Give the Session the App's notebook; point its plain-text journal at the output folder (not for a preview) |
| `bindTraceOrg` / `bindProgress` | Point an open organizer / progress monitor at the current controller (or detach) |
| `adoptStimuli(set,announce)` | Take on a bank, reset reps to `Schedule.startingRepetitions`, push to an open stimulus viewer; `announce = false` suppresses the uncalibrated alert (used by `retuneStimuli`) |
| `warnUncalibratedLevels(set)` | The uncalibrated-levels alert, **scoped to stimgen banks** with ≥ 2 levels; distinguishes a relatively-scaled bank (`LevelScale` present) from a partly calibrated one |
| `currentStrategyIntermixes` | Built-ins by name (`Schedule.strategyIntermixes`); `'custom'` by `PlanIntermixed` |
| `onStrategyChanged` | `refreshPlan` **first**, then `syncAdvanceEnables` — the order that makes a custom plan's answer the one used |
| `chooseCustomStrategy` / `chooseCustomAdvance` | Prompt for a `.m`, add its folder to the path, accept only if it passes `mabr.stim.strategy.validate` / `mabr.stim.advance.validate`; revert on cancel |
| `strategySetting` | The strategy as a setting — never the picker sentinel |
| `isiSeconds` / `checkOverlap` | `[mn,av]` interval; warn when the longest stimulus does not fit the **shortest** interval |
| `syncDesignButton` / `hideDesignerSessionControls` | **Design…** ↔ **Adopt bank**; collapse the stimgen designer's duplicate session widgets (`set_control_visibility(All=false)`, guarded on `ismethod`) |
| `rememberViewerPositions` / `applyWindowPositions` / `defaultViewerPos` | Window layout |
| `configControls` / `liveControls` / `allControls` | The enable groups |
| `setBusy` / `transport` / `setRunTitle` / `setRunReadout` / `setSourceLabel` | Enable state, banners, readouts, bank label (red on a rate mismatch, amber when uncalibrated, green otherwise) |

### The stimgen designer, non-modally

**Design…** opens `stimgen.StimPlayer` and the same button becomes **Adopt bank**.
`StimPlayer` keeps its figure handle private so there is nothing to `uiwait` on — but non-modal
is the better shape anyway: tune, adopt, inspect in the stimulus viewer, adjust again, without
reopening. `hideDesignerSessionControls` collapses every widget that duplicates a setting MABR
owns (Reps, ISI, sample rate, Shuffle/Serial, preview output, Run, Pause) — the duplicates are
inert anyway. It is guarded on `ismethod`, since a rig may have an older submodule checked out;
the per-stimulus **Play**/**Play All** buttons stay, because auditioning a stimulus is the
designer's job.

## Error identifiers

| Identifier | Raised by |
|---|---|
| `mabr:ui:App:alreadyOpen` | The constructor, when a MABR window is already open (it is raised first) |
| `mabr:ui:App:badConfig` | Loading a file with no `MABRConfig` variable (reported on the status line, not thrown to the user) |

## Usage

```matlab
MABR                    % the launcher: genpath + mabr.ui.App
app = mabr.ui.App;      % or directly, keeping the handle
```

The handle's public surface is small; the rest is reached through the objects it owns:

```matlab
figs = app.windows();          % every open MABR window, main window last
app.bringToFront();            % raise them all

app.Audio.describe()           % the current device settings
app.Views.summary()            % which windows open at Start
disp(app.Stimuli.describeSource())

% After the first Start the controller exists:
c = app.Controller;
if ~isempty(c)
    c.AuxPeriod = 1;                       % a slow machine
    if ~isempty(c.LastAlignment), disp(c.LastAlignment.Summary); end
end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[The Main Window]] · [[Running an Experiment]] — every control in context
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — what it drives
- [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — the config control it locks, and the sample rate
- [[mabr.ViewPolicy|mabr.ViewPolicy-Class-Reference]] — Windows to open at Start
- [[mabr.ui.WindowPos|mabr.ui.WindowPos-Class-Reference]] — remembered layout
- [[mabr.pool|mabr.pool-Class-Reference]] · [[mabr.shutdownPool|mabr.shutdownPool-Class-Reference]] — the pool the Settings items size and release
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]], [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]], [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]], [[mabr.ui.StimulusViewer|mabr.ui.StimulusViewer-Class-Reference]], [[mabr.ui.ProgressMonitor|mabr.ui.ProgressMonitor-Class-Reference]], [[mabr.ui.Notes|mabr.ui.Notes-Class-Reference]], [[mabr.ui.TestRunner|mabr.ui.TestRunner-Class-Reference]]
- [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — the notebook it owns
- [[Special Modes]] · [[Test Mode]] · [[Designing Stimuli]] · [[Compute Workers]]
