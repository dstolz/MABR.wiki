# `mabr.ViewPolicy` Class Reference

Member-by-member reference for the smallest of MABR's settings objects — **which viewer
windows open by themselves when a schedule starts**:
[+mabr/ViewPolicy.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/ViewPolicy.m).

For the windows themselves, read [[Viewing Your Data]]; for the menu that edits this, see
[[The Main Window]].

## Table of contents

- [Class diagram](#class-diagram)
- [What it decides, and what it does not](#what-it-decides-and-what-it-does-not)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Persistence](#persistence)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one; `<<value>>` a value class, so `setOpen`
returns a modified copy to reassign. Defaults are shown because each is a decision.

```mermaid
classDiagram
    class ViewPolicy {
        <<value>>
        +LivePlot = true
        +TraceOrganizer = true
        +ProgressMonitor = false
        +Analysis = false
        +StimulusViewer = false
        +Notes = false
        +opens(name)
        +setOpen(name, tf)
        +count()
        +summary()
        +toStruct()
        +names()$
        +labels()$
        +loadPrefs()$
        +savePrefs(obj)$
        +fromStruct(s)$
        #getLogical(name, default)$
        #coerceLogical(v, default)$
    }

    App --> ViewPolicy : Views, owns and persists
    App ..> ViewPolicy : openViewers() asks opens(name) at Start
    App ..> ViewPolicy : Settings > Windows to open at Start
    App ..> ViewPolicy : captureConfiguration / applyConfiguration
```

What `mabr.ui.App.onStart` does with it:

```mermaid
flowchart TB
    S[Start / Preview] --> Q{stimulation only?}
    Q -- yes --> P["progress monitor only<br/>(whatever ViewPolicy says)"]
    Q -- no --> O["openViewers()"]
    O --> T{"opens('TraceOrganizer')<br/>and Send blocks to trace organizer?"}
    O --> L["opens('LivePlot')"]
    O --> A{"opens('Analysis')<br/>and no analysis window up?"}
    O --> R["opens('StimulusViewer'),<br/>opens('ProgressMonitor'), opens('Notes')"]
    T --> W["open only windows that are absent,<br/>never raise or close one already up"]
    L --> W
    A --> W
    R --> W
    W --> F[main window keeps focus]
```

## What it decides, and what it does not

It decides only what opens **by itself** at Start. Every one of these windows is still one
toolbar press away at any moment, and one already open is never closed — or even raised —
by it. Which windows a rig wants up while it acquires is a per-rig habit: one operator
watches the traces and the growing stack, another wants the analysis window and the
progress monitor and nothing else. Until this was a setting, that habit cost two closes and
two presses at every Start.

**The defaults are what MABR always did**: the live view and the trace organizer, nothing
else.

Two interactions are deliberately **not** expressible here, because they are rules about
the run rather than preferences about the layout:

- **The trace organizer additionally needs `Send blocks to trace organizer`**
  (`App.traceTransferEnabled`). With the transfer off nothing would ever arrive in it, and
  a window that stays empty for a whole session is worse than one opened deliberately.
- **A stimulation-only schedule opens the progress monitor alone**, whatever this says.
  There is no trace to plot and no metric to compute from; the plan walking itself run by
  run is the only thing to watch.

And one quirk of a single window: **`Analysis` opens one analysis window only when none is
up.** `mabr.ui.MetricPlot` is deliberately not a singleton, and opening a new one at every
Start would stack a session's worth of them.

A tick in the menu opens and closes nothing *now* — it says what the *next* Start should
come up with. That is also why the submenu is in neither of `App`'s control lists: it is
safe to click mid-schedule.

## Properties

All public, all `(1,1) logical`. The property names are the window names every method
takes.

| Property | Default | Window |
|---|---|---|
| `LivePlot` | `true` | [[mabr.ui.LivePlot\|mabr.ui.LivePlot-Class-Reference]] — the latest sweep and the running mean per condition; what the operator watches while a block runs |
| `TraceOrganizer` | `true` | [[mabr.ui.TraceOrganizer\|mabr.ui.TraceOrganizer-Class-Reference]] — gains a trace as each block finalizes; subject to the transfer preference |
| `ProgressMonitor` | `false` | [[mabr.ui.ProgressMonitor\|mabr.ui.ProgressMonitor-Class-Reference]] — a question asked occasionally rather than watched, though a rig running long interleaved plans often wants it up throughout |
| `Analysis` | `false` | [[mabr.ui.MetricPlot\|mabr.ui.MetricPlot-Class-Reference]] — one online-analysis window, only when none is up |
| `StimulusViewer` | `false` | [[mabr.ui.StimulusViewer\|mabr.ui.StimulusViewer-Class-Reference]] — what is about to be played, a question asked before Start rather than during |
| `Notes` | `false` | [[mabr.ui.Notes\|mabr.ui.Notes-Class-Reference]] — the rig notebook, for an operator who takes notes through every run |

## Methods

| Method | What it does |
|---|---|
| `opens(name)` | Does the window called `name` open at Start? An **unknown name answers `false`** rather than erroring — callers ask by string, and a configuration file may name a window this MABR no longer has |
| `setOpen(name,tf)` | Returns a copy with that window switched on or off. A name this class does not carry is **silently ignored**, for the same reason |
| `count()` | How many windows are switched on |
| `summary()` | One line for the status bar — `'Opens at Start: live plot, trace organizer.'`, or `'No windows open automatically at Start.'` |
| `toStruct()` | Plain struct, one logical field per window, for the `.mabrcfg` configuration file |

## Static methods

| Method | What it does |
|---|---|
| `names()` | `{'LivePlot','Analysis','TraceOrganizer','StimulusViewer','ProgressMonitor','Notes'}` — the property names in the toolbar's order, which is the order the Settings submenu is built in, so the menu reads like the row of buttons it is talking about |
| `labels()` | `{'Live plot','Online analysis','Trace organizer','Stimulus viewer','Progress monitor','Session notes'}` — human names for the same list, in the same order |
| `loadPrefs()` | Restore the last session's choice from MATLAB prefs |
| `savePrefs(obj)` | Persist it |
| `fromStruct(s)` | Inverse of `toStruct`, forgiving field by field; anything that is not a scalar struct returns the defaults |

`names()` is the one list everything iterates — `loadPrefs`, `savePrefs`, `toStruct`,
`fromStruct`, `count`, `summary`, and the App's submenu — so adding a window means adding a
property and a name (and a label), and nothing else can fall out of step.

## Persistence

Like every MABR setting, it persists twice:

| Store | Written by | Read by |
|---|---|---|
| MATLAB prefs, group `MABR`, one key per window: `ViewOpenLivePlot`, `ViewOpenAnalysis`, `ViewOpenTraceOrganizer`, `ViewOpenStimulusViewer`, `ViewOpenProgressMonitor`, `ViewOpenNotes` | `savePrefs`, on every tick in the submenu (`App.onStartupWindow`) | `loadPrefs`, in the `App` constructor |
| `cfg.Views` in a `.mabrcfg`, and the `LastSession` snapshot | `App.captureConfiguration` → `toStruct` | `App.applyConfiguration` → `fromStruct`, which also `savePrefs` the result |

`loadPrefs` and `fromStruct` follow the rule every MABR policy does: **restore whatever
validates, fall back to the default for anything that does not** — a logical, or a numeric
scalar coerced to one. A pref edited by hand must not stop the app from opening.

## Usage

```matlab
v = mabr.ViewPolicy.loadPrefs();
v = v.setOpen('ProgressMonitor', true);     % value class -- reassign
v = v.setOpen('TraceOrganizer', false);
disp(v.summary())                           % 'Opens at Start: live plot, progress monitor.'
mabr.ViewPolicy.savePrefs(v);

% Walk the windows the way the Settings submenu does
names  = mabr.ViewPolicy.names();
labels = mabr.ViewPolicy.labels();
for k = 1:numel(names)
    fprintf('%-18s %d\n', labels{k}, v.opens(names{k}));
end

v.opens('SomethingRemoved')                 % false, no error
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — `Views`, `openViewers`, and the **Windows to open at Start** submenu
- [[mabr.ui.WindowPos|mabr.ui.WindowPos-Class-Reference]] — *where* those windows open, which this does not decide
- [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]], [[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]], [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — the other settings objects, built the same way
- [[Viewing Your Data]], [[The Main Window]], [[Special Modes]]
- [[Verification Suite]] — `verify_view_prefs` covers it
