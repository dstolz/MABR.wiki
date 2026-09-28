# `mabr.ui.RepetitionsDialog` Function Reference

Reference for the modal editor that sets how many times each stimulus is presented:
[+mabr/+ui/RepetitionsDialog.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/RepetitionsDialog.m).

It is a **function**, not a class: it builds a modal `uifigure` over a
`mabr.stim.StimulusSet`, blocks in `uiwait`, and returns a repetition vector. For how
repetitions become a schedule, read [[Stimulus Pipeline]] first.

## Table of contents

- [Diagram](#diagram)
- [Signature](#signature)
- [Two modes](#two-modes)
- [The running total](#the-running-total)
- [Controls](#controls)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Diagram

The dialog's nested callbacks and what it talks to. `#` marks a nested (private) function.

```mermaid
classDiagram
    class RepetitionsDialog {
        <<function>>
        +reps = RepetitionsDialog(stimuli, reps0, isi, isiLabel)
        #makeTable(r)
        #currentReps()
        #onMode()
        #onSpin()
        #onEdit(e)
        #refreshTotal()
        #onOK()
        #onCancel()
    }

    RepetitionsDialog --> StimulusSet : numStimuli, IDs()
    RepetitionsDialog ..> Schedule : startingRepetitions(stimuli)
    RepetitionsDialog ..> WindowPos : restore / remember 'RepetitionsDialog'
    App --> RepetitionsDialog : Reps button, mean ISI and its caption
```

## Signature

```matlab
reps = mabr.ui.RepetitionsDialog(stimuli)
reps = mabr.ui.RepetitionsDialog(stimuli, reps0, isi)
reps = mabr.ui.RepetitionsDialog(stimuli, reps0, isi, isiLabel)
```

| Argument | Default | Meaning |
|---|---|---|
| `stimuli` | required | The `mabr.stim.StimulusSet` to configure. An empty set is refused |
| `reps0` | `mabr.stim.Schedule.startingRepetitions(stimuli)` | Starting counts. A scalar is expanded to every stimulus, a short vector is padded with `0`, and every value is rounded and clamped at `0` |
| `isi` | `1/21.1` s | Interval the duration estimate is built on |
| `isiLabel` | `'<isi> ms ISI'` | Caption for that estimate |

| Returns | Meaning |
|---|---|
| `reps` | `1×N` double of repetition counts, one per stimulus in bank order, or `[]` if the user cancelled or closed the window |

`isiLabel` exists for randomized schedules. A randomized ISI can only be estimated from its
**mean** interval. `mabr.ui.App` always passes the mean interval (`isiSeconds`), and under
**Random** it also passes the caption `'<x> ms mean ISI'`. That way the dialog says what the
estimate is built on, rather than quoting a fixed ISI no single presentation will be spaced
by.

## Two modes

The dialog opens in **Same for all stimuli** when every entry of `reps0` is equal, and in
**Per stimulus** otherwise.

| Mode | Behaviour |
|---|---|
| Same for all stimuli | One spinner (step 16, integers ≥ 0) drives every row. The table is read-only, and switching into this mode (or pressing **Apply to all**) pushes the spinner value into every row |
| Per stimulus | The table's *Repetitions* column is editable, one row per stimulus ID. The spinner and Apply button grey out |

`onEdit` clamps a bad cell edit: a non-numeric, non-finite or negative value reverts to what
the cell held before, and anything else is rounded to an integer. `uitable` would otherwise
let it through.

## The running total

Beneath the table, a live line reads

```text
N stimuli  ·  T presentations  ·  ~<duration> at <isiLabel>
```

with the duration being `T × isi`, formatted as seconds, `m min ss s`, or `h h mm min`. It
updates as values change, so an over-ambitious schedule is obvious before the run rather than
forty minutes into it. A total of **zero** turns the line red and greys **OK**, so an empty
schedule can never be returned.

## Controls

| Row | Control |
|---|---|
| 1 | Mode dropdown |
| 2 | Repetitions spinner + **Apply to all** |
| 3 | Table: *Stimulus ID* (read-only) · *Repetitions* |
| 4 | Running total |
| 5 | **OK** · **Cancel** |

The window is modal, fixed-size (440 × 480), and its position is remembered under
`mabr.ui.WindowPos` name `'RepetitionsDialog'`, both on OK and on Cancel.

## Error identifiers

| Identifier | Raised when |
|---|---|
| `mabr:ui:RepetitionsDialog:empty` | `stimuli` holds no entries |

## Usage

```matlab
set  = mabr.stim.demoStimuli();
reps = mabr.ui.RepetitionsDialog(set, 512, 1/21.1);
if ~isempty(reps)                       % [] = cancelled
    sch = mabr.stim.Schedule(set);
    sch.Repetitions = reps;
end
```

With a randomized ISI, caption the estimate the way `mabr.ui.App` does:

```matlab
avgISI = mean([0.040 0.060]);
reps = mabr.ui.RepetitionsDialog(set, reps, avgISI, ...
    sprintf('%.2f ms mean ISI', 1e3*avgISI));
```

The dialog is interactive and has no verification script of its own.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — `Repetitions`, `startingRepetitions`, `ISIMode`/`MeanISI`
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — the bank the rows come from
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — the Presentation panel that opens it
- [[Stimulus Pipeline]] · [[Running an Experiment]]
