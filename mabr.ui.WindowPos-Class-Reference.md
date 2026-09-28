# `mabr.ui.WindowPos` Class Reference

Member-by-member reference for cross-session window placement:
[+mabr/+ui/WindowPos.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/WindowPos.m).

For what the main window remembers between sessions, read [[The Main Window]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [Why it exists](#why-it-exists)
- [Static methods](#static-methods)
- [Fixed-size windows keep their own size](#fixed-size-windows-keep-their-own-size)
- [A layout, whole: snapshot, applyAll, place](#a-layout-whole-snapshot-applyall-place)
- [The multi-monitor problem](#the-multi-monitor-problem)
- [Who uses it](#who-uses-it)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member.

```mermaid
classDiagram
    class WindowPos {
        <<static only>>
        +restore(fig, name, defaultPos, minSize)$
        +remember(fig, name)$
        +snapshot()$
        +applyAll(s)$
        +place(fig, name)$
        +clampToScreen(pos)$
    }

    App ..> WindowPos : every viewer, and itself
    App ..> WindowPos : captureConfiguration / applyWindowPositions
    AudioSettingsDialog ..> WindowPos
    FilterDialog ..> WindowPos
    RepetitionsDialog ..> WindowPos
    TestRunner ..> WindowPos
    TraceInspector ..> WindowPos
    Notes ..> WindowPos : Notes_name

    note for WindowPos "MATLAB prefs, group MABR, key WindowPos_name"
```

The round trip:

```mermaid
flowchart LR
    O["window opens"] --> R["restore(fig,name,defaultPos,minSize)"]
    R --> C{"valid remembered<br/>position?"}
    C -- yes --> P["clampToScreen, then apply"]
    C -- no --> D["defaultPos, clamped"]
    U["user moves/resizes it"] --> X["window closes"]
    X --> M["remember(fig,name)"]
    M --> PR["prefs: WindowPos_name"]
    PR --> R
    PR --> S["snapshot() → .mabrcfg WindowPos"]
    S --> A["applyAll(s) → prefs"]
    A --> PL["place(fig,name)<br/>moves an open window"]
```

## Why it exists

The acquisition GUI opens its viewers automatically, so **where they land matters**: a
layout the user arranges once should survive quitting MATLAB.

Positions — position **and size**, `[x y w h]` — are stored per-name in MATLAB prefs
alongside the App's other history: group `MABR`, key `WindowPos_<name>`. Everything is
clamped back onto a display that still exists before it is applied, so an unplugged
monitor cannot strand a window off-screen.

## Static methods

| Method | What it does |
|---|---|
| `restore(fig,name,defaultPos,minSize)` | Place a window **being built** at its remembered position, or at `defaultPos` if there is none or the remembered one is malformed (not four finite numbers with positive size). Clamped either way |
| `remember(fig,name)` | Store the window's current position |
| `s = snapshot()` | Every remembered position at once, as one plain struct keyed by window name (the `WindowPos_` prefix dropped). An empty struct when nothing has been remembered |
| `n = applyAll(s)` | Write a snapshot back into the prefs, so the next open of each window lands where it says. Returns how many entries were restored |
| `place(fig,name)` | Move a window **already on screen** onto its remembered position. Does nothing if there is no valid one |
| `pos = clampToScreen(pos)` | Nudge a window fully onto whichever display it actually belongs to |

`minSize` (optional, `[w h]` in pixels) exists because **a window remembered from a version
that needed less room reopens too small to use** — so it is grown to fit rather than
discarding the spot the user chose.

`remember` and `place` are **silent no-ops for a window that has already been destroyed**,
since callers invoke them from close and restore paths where the figure may or may not
still be there.

## Fixed-size windows keep their own size

For a window with `Resize` `'off'`, only the *spot* it was left in is worth remembering —
its size is whatever its layout needs. Honouring a remembered size there is how a fixed
dialog that has since gained a row reopens **clipped**, with its buttons below the window
edge and no way to drag it bigger. So:

- `restore` always takes such a window's size from `defaultPos` (which also repairs a stale
  pref on the next `remember`), and needs no `minSize`;
- `place` keeps the window's current size and moves only its origin.

## A layout, whole: snapshot, applyAll, place

`restore`/`remember` belong to one window at a time. The other three take the store
**whole**, which is what lets a named setup restore the layout it was arranged with and
not just the settings:

- `mabr.ui.App.captureConfiguration` writes `cfg.WindowPos = WindowPos.snapshot()` into
  every `.mabrcfg` — and into the `MABR`/`LastSession` pref the App recalls at the next
  launch — taken *after* `rememberViewerPositions`, so it is the layout on screen rather
  than the one something last closed at.
- `App.applyWindowPositions` restores it: `applyAll` into the prefs, so windows not open
  yet come up in the right place, then `place` on the windows that **are** open (the main
  window, the live view, organizer, stimulus viewer, progress monitor, and a lone analysis
  window), because the point of loading a layout is watching it happen rather than being
  told it will apply next time.

> 🔑 **Positions stay in prefs either way.** A configuration *overwrites* them; it is not a
> second place they live.

`applyAll` is defensive entry by entry, the rule every `loadPrefs` in MABR follows: a file
saved by another version may name windows this one does not have, and one bad entry must
not cost the rest. `snapshot` likewise skips anything that is not four finite numbers, and
logs rather than throws if the prefs cannot be read.

## The multi-monitor problem

`get(0,'ScreenSize')` always reports the **primary monitor only**, no matter how many are
attached.

Clamping against it unconditionally would therefore drag every window on a second monitor
back onto the first on every restore — the exact opposite of what a multi-monitor rig
needs. `clampToScreen` uses `get(0,'MonitorPositions')` instead:

```mermaid
flowchart TB
    A["window centre"] --> B{"which monitor's bounds<br/>contain it?"}
    B -- found --> C["clamp within THAT monitor"]
    B -- none --> D["fall back to the primary display<br/>(the genuine 'that screen is unplugged' case)"]
    C --> E["apply"]
    D --> E
```

The window is only shrunk if it is genuinely larger than the display it belongs to, and
40 px is left at the top for the title bar.

## Who uses it

| Key | Window |
|---|---|
| `MABR` | The main window |
| `LivePlot`, `TraceOrganizer`, `StimulusViewer`, `ProgressMonitor`, `MetricPlot` | The viewers, placed by `mabr.ui.App` on open and remembered on viewer close and app close |
| `AudioSettingsDialog`, `FilterDialog`, `RepetitionsDialog` | The modal dialogs |
| `TestRunner`, `TraceInspector` | Placed by the windows themselves |
| `Notes_<Name>` | A popped-out notebook, per host (`Notes_Session`, `Notes_Traces`) |

Only a **lone** analysis window is remembered or placed: the others sit at cascade offsets,
and storing one of those would walk the remembered origin across the screen a little
further every session.

## Usage

```matlab
mabr.ui.WindowPos.restore(fig, 'LivePlot', defaultPos);            % on open
mabr.ui.WindowPos.restore(fig, 'TestRunner', pos, [620 480]);      % with a floor
mabr.ui.WindowPos.remember(fig, 'LivePlot');                       % on close

s = mabr.ui.WindowPos.snapshot();          % every remembered position
n = mabr.ui.WindowPos.applyAll(s);         % ...written back
mabr.ui.WindowPos.place(fig, 'LivePlot');  % move an open window onto it

pos = mabr.ui.WindowPos.clampToScreen([-2000 100 800 600]);        % rescue a stray
```

Every new window or dialog in MABR is expected to use it, so its position persists
across sessions like the rest.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — `defaultViewerPos`, `rememberViewerPositions`, `applyWindowPositions`, the configuration file
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]], [[mabr.ui.TraceOrganizer|mabr.ui.TraceOrganizer-Class-Reference]], [[mabr.ui.ProgressMonitor|mabr.ui.ProgressMonitor-Class-Reference]], [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — the viewers it places
- [[mabr.ui.Notes|mabr.ui.Notes-Class-Reference]] — the per-host notebook window
- [[The Main Window]] — the configuration file and session recall
