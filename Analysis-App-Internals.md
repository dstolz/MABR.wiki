# 🏗️ Analysis App internals

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

For developers. The model classes underneath are on [[Offline Analysis Classes]]; the tests on [[Verification Suite]].

## Layering

| Layer | Where | Graphics? |
|---|---|---|
| Model classes | `+mabr/+analysis/` (`Session`, `Settings`, `SeriesThreshold`, `SingleTrial`, `Peaks`, `Catalog`, `Project`, `Batch`, `Export`, `ScriptWriter`, `AbrFile`, `Stats`) | none |
| App state | `mabr.ui.analysis.Model` | none (it drives the whole app from a script or a test) |
| Window | `mabr.ui.AnalysisApp` | the shell: menus, toolbar, header, bar, tabs, keys |
| Views | `mabr.ui.analysis.{Browser, SessionView, GridView, SeriesView, TrialView, StudyView}` | one per tab, built the first time it is shown |
| Dialogs | `SettingsDialog, ExportDialog, BatchDialog, BatchReport, ReviewDialog, LevelsDialog, PromptDialog, FigureExport` | non-blocking windows |

**Views never change a Session.** They call Model methods, and every Model method is undoable, autosaved, and announced by an event. Views read `model.Session` at refresh time and never cache it.

**Keys, not rows.** A condition is identified by its key, such as `Stimulus=Tone|AcqMode=conventional|Frequency=8|Level=80`, and a series by the same key without the level. Curation, overrides and manual rejections are stored by key, or by `FileId` + sweep index. That is how they survive a re-segmentation that moves every row. A parameter a stimulus lacks is left out of its key, so a click and a tone never share a condition. A series key always holds Stimulus and, unless the modes are pooled, AcqMode, whatever *Group series by* says (`mabr.analysis.Session.seriesGrouping`).

**Time.** Every time axis goes through `View.timeAxis`/`earTime`/`rawTime`. With a latency offset the axes are in ear time, and everything drawn on them (traces, picks, wave windows) is at raw time minus the offset; a click is converted back to raw time before it reaches `Model.setPeak`. The model searches and stores in raw time, and `mabr.analysis.Peaks.reported` is the one place the offset comes off.

**Atomic steps.** Every Session step computes into locals and commits in one block. A cancel is a progress sink throwing `mabr:analysis:cancelled`, so a cancelled step changes nothing, and the status line says "Cancelled during … — nothing changed". `Model.runJob` is the one place that turns a long call into a progress window with Cancel.

## Events

Events carry a `mabr.ui.analysis.ChangeData` (`What`, `Keys`, `Text`, `Level`, `Source`), in a fixed order per Model method:

| Model method | Events, in this order |
|---|---|
| openRoot, rescan | BusyChanged(busy) → RootChanged → ProjectChanged(all) → SettingsChanged → StatusChanged → BusyChanged(idle) |
| openSession, openAdjacent, nextInQueue | [BusyChanged(busy)] → SessionChanged → SelectionChanged → StatusChanged → [BusyChanged(idle)] |
| analyze, refit, ensureRaw, applyFileUse, setSessionOverrides | BusyChanged(busy) → ResultsChanged(all) → StatusChanged → BusyChanged(idle) |
| setSettings, applyProfile | SettingsChanged → [ResultsChanged(thresholds) when re-fitted] → StatusChanged |
| threshold curation | ResultsChanged(curation, Keys = series) → StatusChanged(save) |
| peak edits | ResultsChanged(peaks, Keys = the series' conditions) → StatusChanged(save) |
| rejections | BusyChanged(busy) → ResultsChanged(rejection) → StatusChanged(save) → BusyChanged(idle) |
| labels, columns, pools | ProjectChanged(labels / columns / pools, Keys) → StatusChanged(save) |
| undo, redo | the events of the action undone |

`SessionChanged` means "rebuild everything". A hidden tab only marks itself dirty and redraws when it is shown.

## Key routing and the R2021b floor

`AnalysisApp.dispatchKey` follows one rule. Letters reach a command only while `Model.KeyTarget == "plot"` and the current object is not a text component; Ctrl and F-key chords always do. Every component callback goes through `app.cb(fcn,area)`, which records whether the user is in the workspace or the browser.

Anything newer than R2021b is reached only through `mabr.ui.analysis.Compat`, such as double-click callbacks, `focus`, placeholders, row selection and themes. Each call there checks `isprop`/`try` before using the newer feature. `verify_offline_app` scans every other GUI file for those identifiers and plants one to prove the scan can fail.

**The mouse.** The window's `WindowButtonMotionFcn` asks the active view for the pointer it wants there (`View.hoverPointer`: the resize arrows over a threshold divider), and sets it only when it changes (`Compat.setPointer`, which never errors). A threshold drag is one `mabr.ui.analysis.ThresholdDrag`: the view makes it on a press over its divider and the drag owns the window's motion, button-up and key callbacks until the release, then puts them back. Its rule is a pure static (`ThresholdDrag.outcome`), and its decision goes through the same Model call as the matching button (`ThresholdDrag.apply`). The verification scripts drive it as MATLAB would: they set the figure's `CurrentPoint`, which the axes' `CurrentPoint` follows, and call those callbacks.

**`tests/manual/spike_uifigure_input.m`** is the one check a script cannot make. It reports which callbacks fire, in which order, when a person types into an edit field, edits a table cell, arrows through a tree, and clicks an axes then presses keys. Run it once on R2021b and once on the release in use. It is not part of the suite.

## Prefs and windows

Prefs are written **only** from a control a user operated, never from a setter, a constructor, or a Model method a script calls. `mabr.ui.AnalysisApp.prefKeys()` lists every key the app may write. Every window restores and remembers its position through `mabr.ui.WindowPos`.

## Testing

The verification scripts are `verify_offline_*`: files, stats, thresholds, session, analyze, catalog, export, script, app, browser, grid, series, trials, study and dialogs. See [Testing](Verification-Suite). They run on synthetic data with known truth (`mabrtest.SyntheticABR`). The view tests share a small analysed study (`mabrtest.OfflineFixture`) and guard every pref (`mabrtest.prefGuard`). Every window is invisible, every dialog is stubbed, and timers are off (`AutoRefresh=false`, `flush()`).

`tests/smoke_offline_analysis.m` runs the same classes and window over the real study folder. It asserts that the folder is unchanged afterwards.
