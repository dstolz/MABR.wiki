# `mabr.ui.StimulusViewer` Class Reference

Member-by-member reference for the read-only bank inspector:
[+mabr/+ui/StimulusViewer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/StimulusViewer.m).

Read [[Designing Stimuli]] first for where a bank comes from.

## Table of contents

- [Class diagram](#class-diagram)
- [The "sight" in "sight unseen"](#the-sight-in-sight-unseen)
- [Properties](#properties)
- [Methods](#methods)
- [One shared 0 dB reference](#one-shared-0-db-reference)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class StimulusViewer {
        <<handle>>
        +Stimuli
        +Figure
        #List
        #Info
        #axWave
        #axSpec
        +StimulusViewer(set)
        +delete()
        +setStimuli(set)
        +show()
        +isvalidView()
        #build()
        #count()
        #refresh(resetSelection)
        #draw()
        #clearAxes()
        #describe(idx)
        #spectrum(w, Fs)$
    }

    StimulusViewer --> StimulusSet : read-only
    App --> StimulusViewer : owns, pushes each new bank
    StimulusViewer ..> hideAxesToolbar : both axes
```

Window layout:

```mermaid
flowchart LR
    L["multi-select list<br/>one row per entry"] --> W["time-domain axes"]
    L --> S["magnitude spectrum axes"]
    L --> D["details pane:<br/>duration, rate, peak/rms,<br/>alternatePolarity, params"]
```

## The "sight" in "sight unseen"

MABR plays whatever the external stimulus package hands it, sight unseen. This viewer is
the sight: it lists every entry in a
[[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] and plots the selected
waveform(s) in time and in frequency, so an operator can **confirm the bank is the one
they meant to load before committing a subject to it**.

It is read-only and holds no state of its own beyond the selection. It never modifies the
bank; `mabr.ui.App` simply pushes a new set into it whenever one is loaded.

> 💡 **It opens on demand by default.** Unlike the live view and the organizer, this one
> inspects what is *about to be played* rather than what is coming back — so
> `mabr.ui.App` builds it on the first press of the loudspeaker toolbar button, and
> opens it at Start only if **Settings ▸ Windows to open at Start** ticks it
> (`mabr.ViewPolicy.StimulusViewer`, off by default). A plain raise deliberately
> does **not** re-push the bank — `App.onStimViewer` calls `setStimuli` only when the bank
> has actually changed — so your selection survives. It asks whether the window is new
> *before* building, because the constructor opens the window itself and checking
> afterwards would always say "not new"; a new window gets its remembered position from
> [[mabr.ui.WindowPos|mabr.ui.WindowPos-Class-Reference]] (key `StimulusViewer`).

## Properties

### `SetAccess = private`

| Property | Type | Notes |
|---|---|---|
| `Stimuli` | `mabr.stim.StimulusSet` | The bank being viewed |
| `Figure` | `uifigure` | Readable so callers can export it. Named `MABR Stimulus Viewer`, tagged `MABR_STIMVIEWER` — which is how `mabr.ui.App`'s *bring all windows to the front* recognises it |

### Private

`List`, `Info`, `axWave`, `axSpec`.

## Methods

| Method | What it does |
|---|---|
| `StimulusViewer(set)` | Own figure, first entry shown. `set` is optional; with none (or an empty bank) the list is disabled and the details pane says no bank is loaded |
| `setStimuli(set)` | Adopt a new bank |
| `delete()` | Close the window with the object |
| `show()` | Raise the window, **building it first if it was closed** |
| `isvalidView()` | Is the window still there? |
| `build()` (private) | The window: list and details on the left, time and spectrum `uiaxes` on the right, both passed through `hideAxesToolbar` ([[mabr.ui functions\|mabr.ui-Functions-Class-Reference]]) |
| `refresh(resetSelection)` (private) | Rebuild the list from the bank, then redraw |
| `draw()` (private) | Plot the selection — waveforms, spectra, legend and title |
| `describe(idx)` (private) | The details pane: everything about one entry, or a roll-call of many |
| `spectrum(w,Fs)` (private, static) | Single-sided magnitude spectrum of one presentation |

`setStimuli` **resets the selection to the first entry**: a selection cannot survive a
different bank. `refresh` keeps the current selection where the new bank is long enough to
hold it.

`spectrum` applies a Hann window — a gated pip ends abruptly — and zero-pads to at least
4096 points, so a very short stimulus still resolves something to look at.

The axes come with the interactive axes toolbar switched off, as every axes MABR creates
does (`mabr.ui.hideAxesToolbar`). The time axis spans the **longest** selected entry so
overlaid traces stay aligned; the spectrum axis is log-frequency from 0.1 kHz to Nyquist,
−90 to +5 dB.

## One shared 0 dB reference

Select several entries to overlay them. **The spectra of an overlay share one 0 dB
reference — the loudest of the selection.**

```mermaid
flowchart LR
    A["60 dB entry"] --> R["0 dB ref = loudest selected"]
    B["40 dB entry"] --> R
    C["20 dB entry"] --> R
    R --> P["overlaid spectra:<br/>level differences stay visible"]
```

Normalizing each curve to its own peak would flatten exactly the thing a level series is
for. Sharing one reference keeps a 20 dB step looking like a 20 dB step.

## Usage

```matlab
sv = mabr.ui.StimulusViewer(set);   % own figure, first entry shown
sv.setStimuli(otherSet);            % swap the bank being viewed
sv.show();                          % raise (rebuilds a closed figure)

if ~sv.isvalidView(), sv.show(); end
```

From the app, it is the loudspeaker button on the toolbar.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — what it inspects
- [[Stimulus Pipeline]] — what the entries must satisfy
- [[Designing Stimuli]] — designing a bank, then looking at it here
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — the owner
- [[mabr.ViewPolicy|mabr.ViewPolicy-Class-Reference]] — whether it opens at Start
- [[mabr.ui functions|mabr.ui-Functions-Class-Reference]] — `hideAxesToolbar`
- [[Viewing Your Data]]
