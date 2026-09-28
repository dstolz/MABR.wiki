# `mabr.stim.StimulusSet` Class Reference

Member-by-member reference for the bank of pre-computed stimuli MABR plays:
[+mabr/+stim/StimulusSet.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/StimulusSet.m).

The contract itself is written out in full in [[Stimulus Pipeline]]; this page is
the class card for the object that enforces it.

## Table of contents

- [Class diagram](#class-diagram)
- [A StimulusSet is inert](#a-stimulusset-is-inert)
- [The entry contract](#the-entry-contract)
- [Properties](#properties)
- [Instance methods](#instance-methods)
- [The parameter table](#the-parameter-table)
- [Static methods](#static-methods)
- [Provenance, not contract](#provenance-not-contract)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class StimulusSet {
        <<handle>>
        #ReservedFields$
        +Stimuli
        +SampleRate
        +Source
        +StimulusSet(stim, cfg, source)
        +numStimuli()
        +get(i)
        +signal(i)
        +timing(i)
        +alternatesPolarity(i)
        +id(i)
        +IDs()
        +duration(i)
        +maxDuration()
        +defaultRepetitions()
        +meta(i)
        +paramTable(idx)
        +describeSource()
        +isCalibrated()
        #checkRange(i)
        #informativeNames(s)$
        #paramUnit(name)$
        +validate(s, idx, cfg)$
        +fromFile(ffn, cfg)$
        +emptySource()$
        +normalizeSource(src)$
    }

    Schedule --> StimulusSet : Set
    App --> StimulusSet : Stimuli
    StimulusViewer --> StimulusSet : read-only
    AcqController ..> StimulusSet : paramTable for the live view
    fromStimgen ..> StimulusSet : builds one
    demoStimuli ..> StimulusSet : builds one
    StimulusSet ..> Block : meta(i) becomes Stim.Meta
```

Where a bank comes from, and where it goes:

```mermaid
flowchart LR
    SPL[".spl — stimgen bank"] --> FS[fromStimgen]
    SP["live StimPlayer / StimPlay / StimType"] --> FS
    MAT[".mat — struct array or saved set"] --> FF["fromFile"]
    SPL -.->|"fromFile dispatches"| FF
    FS --> SS[StimulusSet]
    FF --> SS
    DEMO["demoStimuli()"] --> SS
    SS --> SCH[Schedule]
    SCH --> SPEC["render spec<br/>(PlayPlan)"] --> ENG[Engine]
    SS --> META["meta(i)"] --> BLK[Block] --> ABR[".abr SIG"]
    SS --> PT["paramTable(idx)"] --> LIVE["LivePlot, strategy ctx"]
```

## A StimulusSet is inert

**MABR does not generate signals and does not calibrate.** An external package supplies
precomputed, calibrated waveforms; this class wraps and validates them and does nothing
else with them.

In particular it holds **no opinion about presentation**. The spacing between stimuli,
how entries are combined across the array, and how many times each is repeated are all
decided by [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] from settings the
operator chooses in the GUI. A `StimulusSet` is a bank of waveforms and nothing more.

### One clock

Every entry must share one `SampleRate` (`mabr:stim:StimulusSet:mixedRates`), and that
rate must equal `Config.DACSampleRate` (`mabr:stim:StimulusSet:sampleRate`). The ring
buffer and sweep windowing assume it. `Config.DACSampleRate` comes from the device
setting (`mabr.AudioSettings.SampleRate`), so changing the rig's rate means re-rendering
the bank at the new one, which `fromStimgen` and `demoStimuli` can do and a hand-built
bank cannot.

## The entry contract

Each element of the struct array describes **one presentation** of one stimulus, not a
repeated train.

| Field | Required | Meaning |
|---|---|---|
| `signal` | ✅ | `[N × 1]` precomputed, calibrated waveform for a **single** presentation. No repetition, no ISI padding, no timing channel. Stored as `single` |
| `ID` | ✅ | Name identifying the stimulus condition. Stored as `char` |
| `SampleRate` | | Defaults to `Config.DACSampleRate`. Every entry must agree |
| `Repetitions` | | Per-entry starting repetition count, used as the GUI's initial value |
| `Timing` | | `[N × 1]` explicit timing channel, the same length as `signal`; otherwise MABR synthesizes a unit pulse over the presentation |
| `alternatePolarity` | | Present this entry with alternating polarity. Normalized to a `logical` scalar, `false` when absent |
| `informativeParams` | | The passthrough fields that identify this condition, declared explicitly (cellstr or string array) |

**Any other field is carried through untouched** into the block metadata that reaches the
saved `.abr` file, so an external package can add parameters without MABR changing.

> ⚠️ **`alternatePolarity` does not add presentations.** The repetition count is
> unchanged; it is *split* between the two polarities. See
> [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] § Alternating polarity.

### Why `informativeParams` is worth declaring

Left absent, MABR infers the list: **every numeric scalar extra**. That is exactly right
for a hand-built bank whose only extras *are* its parameters.

A generator emits far more than that. A stimgen `Tone` variant carries `Duration`,
`WindowDuration`, `OnsetPhase` and more, and every name on this list becomes a **grouping
dimension** in the offline pipeline. A source that knows which of its parameters actually
vary should say so rather than let MABR guess from types. `fromStimgen` does.

One rule applies either way (the private static `informativeNames`): **only names that
actually arrived as fields survive.** A generator naming a parameter it then failed to
pass through would otherwise put a phantom grouping dimension into every `.abr` it wrote.
`meta` and `paramTable` share this one rule.

## Properties

### `Constant, Access = private`

`ReservedFields` — the seven names above that MABR interprets itself. Everything else is
passthrough metadata.

### `SetAccess = private`

| Property | Type | Meaning |
|---|---|---|
| `Stimuli` | `(1,:) struct` | The validated, normalized struct array |
| `SampleRate` | `(1,1) double` | The common DAC rate for every entry (`Config.DACSampleRate` for an empty bank) |
| `Source` | `(1,1) struct` | Provenance; see [below](#provenance-not-contract) |

## Instance methods

| Method | Returns | Notes |
|---|---|---|
| `StimulusSet(stim,cfg,source)` | | All optional. `cfg` defaults to `mabr.Config`; an empty `stim` gives an empty bank; `source` is normalized by `normalizeSource` |
| `numStimuli()` | count | |
| `get(i)` | the entry struct | |
| `signal(i)` | `[N × 1] single` | |
| `timing(i)` | `[N × 1]` or `[]` | `[]` means "synthesize a pulse over the presentation" |
| `alternatesPolarity(i)` | logical | With no argument, the flag for the whole bank |
| `id(i)` / `IDs()` | char / cellstr | |
| `duration(i)` | s | The **full** signal length, not a trailing-zero-trimmed estimate. With no argument, every entry |
| `maxDuration()` | s | Longest single presentation, the worst case for ISI overlap. `0` for an empty bank |
| `defaultRepetitions()` | `[1×n]` | The entry's own `Repetitions` where supplied, else `0` meaning "no preference" |
| `meta(i)` | struct | Metadata handed to `mabr.data.Block` and on to the `.abr` writer |
| `paramTable(idx)` | struct | The informative numeric parameters of a set of entries, as a table; see [below](#the-parameter-table) |
| `describeSource()` | char | One-line provenance for the status line / bank label |
| `isCalibrated()` | `[tf,known]` | See below |

Every indexed accessor checks its index (`mabr:stim:StimulusSet:range`) and takes a
**scalar** one.

> 💡 **`duration` is not trimmed on purpose.** The whole waveform is summed into the run
> at each onset, so the whole waveform is what can collide with the next presentation.
> Trimming trailing zeros would make the overlap warning optimistic.

### What `meta(i)` carries

| Field | Value |
|---|---|
| `ID` | The entry's ID |
| `alternatePolarity` | Reserved, but carried anyway: how the condition was presented is part of what it means |
| every passthrough field | Untouched |
| `informativeParams` | The informative names (declared or inferred) |
| `Label` | `{'ID = …', 'Frequency = 8', …}`, one string per informative parameter |

### `isCalibrated` returns two things

| Output | Meaning |
|---|---|
| `tf` | Every entry says it was built against a measurement (`Calibrated` is true on all of them) |
| `known` | The bank said **anything** about calibration at all (the entries carry a `Calibrated` field) |

A bank is a unit here. Half-calibrated is not a state worth reporting as calibrated,
since the levels across it are then not comparable.

The second output is what keeps the first honest. A bank that never carried the field
(any `.mat` from an external package, anything written before this existed) is
**unknown**, not uncalibrated, and callers must not label it either way. Treating silence
as "uncalibrated" would put a warning on a properly calibrated bank, which teaches people
to ignore the warning that matters. `demoStimuli` and `fromStimgen` both state the field,
which is what turns an uncalibrated bank's label amber.

## The parameter table

`P = paramTable(idx)` answers three questions about a set of entries at once: which
parameters they share, what each entry's value is, and which of those actually vary.

| Field | Shape | Meaning |
|---|---|---|
| `Names` | `{1 × nP}` | Parameter names, in the order the first entry declares them |
| `Values` | `[nStim × nP]` | The value of each, row-aligned with `idx` (NaN where an entry lacks one) |
| `Varying` | `(1 × nP) logical` | Parameters that take more than one value across `idx` |
| `Units` | `{1 × nP}` | `'kHz'` for `Frequency`, `'dB'` for `Level`, `''` otherwise |
| `IDs` | `{1 × nStim}` | Each entry's ID |

`idx` defaults to the whole bank. Three rules make the table trustworthy:

- **Only names shared by every requested entry.** A parameter only some of them carry
  cannot describe the set, and a half-filled column would sort and group on values that
  mean nothing.
- **Only numeric scalars.** This is a table of dimensions to sort, group, and shade by,
  and a name with no order over its values cannot do any of those. The full metadata of
  an entry, categorical fields included, is `meta()`.
- **Units are claimed only where the toolbox fixes them.** `Frequency` in kHz and `Level`
  in dB are the two `fromStimgen` converts into and `mabr.data.io.buildFilename` writes
  back out. Everything else is left unitless rather than guessed at. A label reading
  `5 ms` over a parameter that was actually seconds is worse than one reading
  `Duration 0.005`.

> 🔑 **The scope you ask about matters.** `Varying` is answered for exactly the entries
> asked for. A blocked run holds a single condition and therefore varies nothing, so
> `mabr.ui.AcqController` asks for the **whole bank** and slices out the rows of the run
> it is about to play. Which parameters are informative is a property of the experiment,
> not of one run. `mabr.stim.strategy.context` hands the whole-bank table to a custom
> strategy as `ctx.params`.

## Static methods

### Public

| Method | What it does |
|---|---|
| `validate(s,idx,cfg)` | Validate and normalize one entry against the contract |
| `fromFile(ffn,cfg)` | Load a bank from file, dispatching on extension |
| `emptySource()` | The empty provenance struct |
| `normalizeSource(src)` | Fill a partial source description out to the full field set |

`fromFile` dispatches: a **`.spl`** is a stimgen bank (parameters, regenerated at the DAC
rate; see `mabr.stim.fromStimgen`). Anything else is read as a `.mat` holding either a
saved `StimulusSet` or a struct array with `signal` + `ID`; the first variable that is
either wins. A struct array read this way is tagged `Source.Kind = 'file'` with its path.

`validate` converts `signal` (and `Timing`) to a `single` column and `ID` to `char`, fills
`SampleRate` and `alternatePolarity`, and normalizes `informativeParams` to a row cellstr.
`alternatePolarity` is normalized rather than left absent so every entry carries the
field: struct-array concatenation needs one common field set.

### `Access = private`

| Method | What it does |
|---|---|
| `informativeNames(s)` | The informative parameter names of one entry, and the passthrough fields they were chosen from |
| `paramUnit(name)` | The unit a parameter is carried in |

## Provenance, not contract

`Source` is a struct (`Kind` / `File` / `Calibration` / `Generated`) that no entry
carries and nothing in acquisition reads.

| Field | Meaning |
|---|---|
| `Kind` | `'stimgen'` \| `'file'` \| `'demo'` \| `''` (unknown) |
| `File` | Source path, where there was one |
| `Calibration` | The `.esgc` file the waveforms were built against, if any |
| `Generated` | `datetime` the bank was materialized (`NaT` when unknown) |

It exists because a calibrated stimgen bank and the uncalibrated demo bank are otherwise
**indistinguishable once they are struct arrays**, which is exactly the confusion worth
being unable to have. `mabr.ui.App` shows it beside the entry count (amber, not green,
when uncalibrated), `mabr.data.io` writes it into the `.abr` as provenance, and it is what
`App.applyConfigStimuli` uses to reload the bank a `.mabrcfg` was saved with. It is also
what `App.retuneStimuli` regenerates from when the device rate changes.

`describeSource()` reads it as `stimgen`, `built-in demo`, or the file name, followed by
`, cal <file>` when a calibration file is named, or ` (uncalibrated)` when the bank knows
it is uncalibrated. With no `Kind` it returns `''`: a bare "(uncalibrated)" would read as a
claim about a bank MABR knows nothing about.

## Error identifiers

| Identifier | When |
|---|---|
| `mabr:stim:StimulusSet:notStruct` | The definition is not a struct array |
| `mabr:stim:StimulusSet:badEntry` | An entry is not a scalar struct |
| `mabr:stim:StimulusSet:noSignal` / `noID` | An entry lacks a non-empty `signal` / `ID` |
| `mabr:stim:StimulusSet:badRate` | An entry's `SampleRate` is not a scalar |
| `mabr:stim:StimulusSet:badAltPolarity` | `alternatePolarity` is not a logical scalar |
| `mabr:stim:StimulusSet:badInformativeParams` | `informativeParams` is not a cellstr or string array |
| `mabr:stim:StimulusSet:timingLength` | `Timing` and `signal` differ in length |
| `mabr:stim:StimulusSet:mixedRates` | Entries do not share one `SampleRate` |
| `mabr:stim:StimulusSet:sampleRate` | The shared rate is not `Config.DACSampleRate` |
| `mabr:stim:StimulusSet:range` | Index out of range, or not a scalar |
| `mabr:stim:StimulusSet:noStimuli` | `fromFile` found no stimulus definition in the file |

## Usage

```matlab
cfg = mabr.Config;

set = mabr.stim.demoStimuli(cfg);            % a StimulusSet already
fprintf('%d entries, %g Hz — %s\n', ...
    set.numStimuli(), set.SampleRate, set.describeSource());

for i = 1:set.numStimuli()
    fprintf('%-12s %6.2f ms  alt=%d\n', ...
        set.id(i), 1e3*set.duration(i), set.alternatesPolarity(i));
end

[cal,known] = set.isCalibrated();            % false, true for the demo bank

P = set.paramTable();                        % Frequency and Level both vary
disp(P.Names(P.Varying));
```

Build one by hand — the whole contract in five lines:

```matlab
s(1).signal = pip;   s(1).ID = 'pip_8k_60';  s(1).Frequency = 8;  s(1).Level = 60;
s(2).signal = pip2;  s(2).ID = 'pip_8k_40';  s(2).Frequency = 8;  s(2).Level = 40;
[s.informativeParams] = deal({'Frequency','Level'});
[s.alternatePolarity] = deal(true);
set = mabr.stim.StimulusSet(s, cfg);
```

From a file:

```matlab
set = mabr.stim.StimulusSet.fromFile('C:\banks\session.spl', cfg);
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Stimulus Pipeline]] — the contract in full, with worked examples
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — what decides presentation
- [[mabr.stim.fromStimgen|mabr.stim.fromStimgen-Class-Reference]] — the suggested source
- [[mabr.stim.demoStimuli|mabr.stim.demoStimuli-Class-Reference]] — the built-in test bank
- [[mabr.stim.strategy|mabr.stim.strategy-Class-Reference]] — where `paramTable` reaches a custom strategy
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]] — where `paramTable` labels, orders, and groups the live means
- [[Designing Stimuli]] — the suggested source, and what `fromStimgen` does to a bank
- [[mabr.ui.StimulusViewer|mabr.ui.StimulusViewer-Class-Reference]] — looking at one before you commit a subject to it
- [[Data Model and File Formats]] — where `meta(i)` ends up
