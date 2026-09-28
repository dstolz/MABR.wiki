# `mabr.stim.fromStimgen` Function Reference

Reference for the bridge from the stimgen package to MABR's stimulus contract:
[+mabr/+stim/fromStimgen.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/fromStimgen.m).
It turns stimgen stimuli into a [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]].

Read [[Designing Stimuli]] first for the workflow; this page is what the function does to
a bank on the way through.

## Table of contents

- [Signature](#signature)
- [Where it sits](#where-it-sits)
- [One variant, one entry](#one-variant-one-entry)
- [Regenerated, not resampled](#regenerated-not-resampled)
- [Pinning the variant](#pinning-the-variant)
- [What an entry carries](#what-an-entry-carries)
- [Uncalibrated levels are made relative](#uncalibrated-levels-are-made-relative)
- [What is deliberately dropped](#what-is-deliberately-dropped)
- [Reading a `.spl` from disk](#reading-a-spl-from-disk)
- [Error identifiers](#error-identifiers)
- [`mabr.stim.stimgenAvailable`](#mabrstimstimgenavailable)
- [Usage](#usage)
- [See also](#see-also)

## Signature

```matlab
set = mabr.stim.fromStimgen(src)
set = mabr.stim.fromStimgen(src, cfg)
set = mabr.stim.fromStimgen(src, cfg, Name=Value)
```

| Argument | Default | Meaning |
|---|---|---|
| `src` | required | A `.spl` file path, a `stimgen.StimPlayer`, one or more `stimgen.StimPlay`, or one or more `stimgen.StimType` |
| `cfg` | `mabr.Config` | Supplies `DACSampleRate`, the rate every variant is regenerated at |
| `AlternatePolarity` | `false` | Applied to every entry. stimgen has no polarity concept; MABR owns it |
| `Calibration` | `''` | Path of the `.esgc` the bank was built against, recorded as provenance in `Source.Calibration` |

Returns a `StimulusSet` with `Source.Kind = 'stimgen'`, `Source.File` set for a `.spl`,
and `Source.Generated` stamped now.

## Where it sits

```mermaid
flowchart LR
    SPL[".spl path"] --> RB["readBank"]
    PLR["StimPlayer"] --> PI["playItems<br/>(+ repsHidden)"]
    SPY["StimPlay"] --> PI
    STY["StimType"] --> IT
    RB --> IT["[Stim, Reps] work list"]
    PI --> IT
    IT --> CP["copy(), Fs = DACSampleRate,<br/>VariantReselectOnUpdate = false"]
    CP --> V["set_variant_index(v)<br/>for every variant"]
    V --> BE["buildEntry"]
    BE --> U["uniqueIDs"]
    U --> RL["relativeLevels"]
    RL --> SS["StimulusSet(entries, cfg, source)"]
```

It is what **Load bank…** calls for a `.spl` (through `StimulusSet.fromFile`) and what the
Stimulus panel's **Adopt bank** button calls on the live designer
(`fromStimgen(app.Designer, app.Config)`).

## One variant, one entry

A stimgen property assigned a vector expands into variant combinations: a `Tone` with
`Frequency = [8000 16000]` and `SoundLevel = [30 60]` is **four** variants. That is
already MABR's unit (one `StimulusSet` entry is one presentation of one condition), so the
conversion is a flatten over three nested levels and nothing is reinterpreted on the way
through:

```mermaid
flowchart LR
    A["StimPlayer.StimPlayObjs"] --> B["StimPlay.StimObj<br/>(1,:), each inherits the item's Reps"]
    B --> C["variants<br/>get_variant_info().NumCombinations"]
    C --> D["one entry each"]
```

## Regenerated, not resampled

`stimgen.StimType.Fs` defaults to 97656.25 Hz (a TDT rate), and a bank carries whatever
rate it was authored at, while `StimulusSet` requires `Config.DACSampleRate`. stimgen
synthesizes from parameters rather than storing waveforms, so each stimulus is `copy()`-ed,
given `Fs = cfg.DACSampleRate`, and regenerated natively at the DAC rate: no resampling, no
interpolation artifacts.

This is **why the function imports parameters and never a bank's cached `Signal`**. It is
also what lets `mabr.ui.App.retuneStimuli` re-synthesize a stimgen bank when the device
rate changes. The copy is taken because `StimType` is `matlab.mixin.Copyable`: forcing `Fs`
never mutates the objects a live `StimPlayer` is showing.

## Pinning the variant

> ⚠️ **`VariantReselectOnUpdate` must be forced `false` first.** With it at its default,
> every `selected_value()` call *outside* an update cycle silently re-runs the selector and
> advances the active index. Metadata read back after `set_variant_index` would then
> describe a *different* variant than the `Signal` just generated under it, and an 8 kHz
> waveform would be saved labelled 16 kHz. The signal is always right; it is the
> description that drifts.

`set_variant_index(v)` locks the index, calls `update_signal`, and releases, so nothing can
reselect underneath the read. `tests/verify_stimgen_import.m` FFTs each waveform against
its own label to catch exactly this.

## What an entry carries

`buildEntry` produces one struct per variant:

| Field | Value |
|---|---|
| `signal` | `single(Signal(:))`; an empty signal is refused |
| `SampleRate` | The regenerated `Fs` (the DAC rate) |
| `Repetitions` | The play item's `Reps`, or `0` = no opinion (see below) |
| `alternatePolarity` | The `AlternatePolarity` option |
| `Level` | stimgen's `SoundLevel`, in dB |
| `Frequency` | stimgen's `Frequency` **divided by 1000** (Hz → kHz), where the stimulus has one |
| *each varying property* | Every other property in the variant's `PropertyNames` whose value is a numeric scalar, under stimgen's own name |
| `informativeParams` | `'Level'`, then `'Frequency'` where present, then the varying properties above — **declared**, not inferred |
| `ID` | `<DisplayName or class>_<Param><value>_…`, made a valid name, then disambiguated |
| `StimClass` | The stimgen class name |
| `VariantIndex` | The variant number within its stimulus |
| `Calibrated` | `true` only where `ApplyCalibration` is on and `CalibrationData` is present |
| `CalibrationTime` | The calibration's timestamp as `yyyy-MM-dd HH:mm:ss`, or `''` |
| `LevelScale` | Only on an entirely uncalibrated bank; see [below](#uncalibrated-levels-are-made-relative) |

Two unit reconciliations happen here and nowhere else: `SoundLevel` → `Level`, and
`Frequency` Hz → kHz. `mabr.data.io.buildFilename` reads both by name and unit to match
the offline pipeline's filename regex. `informativeParams` is declared because a stimgen
variant carries far more numeric fields than it varies (`Duration`, `WindowDuration`,
`OnsetPhase`, …), and every name on that list becomes a grouping dimension offline.

**IDs name the `.abr` files**, one per condition, so two entries sharing one would
overwrite each other's results. Two variants can collide legitimately (a bank holding the
same stimulus twice, or a varying property that is not a numeric scalar and so never
reached the name), so duplicates are suffixed `_<index>` and logged rather than refused.

`Calibrated` is stated on every entry, true or false, which is what makes
`StimulusSet.isCalibrated` return `known = true` for a stimgen bank. stimgen keeps no
record of which `.esgc` a calibration was loaded from, so a file path lives on the set's
`Source` (from the `Calibration` option), not on the entries.

## Uncalibrated levels are made relative

stimgen turns dB SPL into volts inside `apply_calibration`, which returns immediately when
no calibration is loaded. So `SoundLevel` never reaches the amplitude, and a 30/60/90 dB
series would arrive as three **identical** waveforms. That is the one way an uncalibrated
bank misleads rather than merely under-delivers: nothing in the recording would say the
levels did not actually differ.

Absolute SPL is unknowable without a measurement, but the spacing is not, because dB is a
ratio. So `relativeLevels` rescales an **entirely** uncalibrated bank relative to its own
loudest entry:

```text
LevelScale(i) = 10^((Level(i) - max(Level)) / 20)
signal(i)     = signal(i) * LevelScale(i)
```

| Case | What happens |
|---|---|
| No entry calibrated, at least two finite levels | Every entry rescaled, `LevelScale` recorded on each (it passes through to the `.abr`) |
| No entry calibrated, one level (or a non-finite one) | Nothing to space; left alone |
| Any entry calibrated | Left alone. Calibrated volts are already right, and a partly calibrated bank has no common reference to be relative to |

> 🔑 **The reference is the top of the bank, never a fixed dB.** The loudest waveform
> keeps exactly the amplitude stimgen normalized it to, so this can only ever
> **attenuate**: no bank acquires a clipping risk it did not already have.

`Calibrated` stays `false` either way. `mabr.ui.App` warns rather than refuses: an amber
bank label, and a dialog on adopt that names which case it is (it branches on the
presence of `LevelScale`). `verify_stimgen_import` asserts a 30 and a 60 dB entry come
back exactly 30 dB apart.

## What is deliberately dropped

MABR owns presentation, and `mabr.stim.Schedule` decides it. So these are logged and
ignored rather than half-honoured:

| stimgen setting | Why it is dropped |
|---|---|
| `StimPlay.ISI`, `StimPlayer.ISI`, a bank's `ISI` | `Schedule` has fixed and randomized ISI of its own, and adopting a bank must not silently retime a schedule already configured around it |
| `SelectionType`, `StimOrder` | Duplicate `Schedule.Strategy` |
| `Reps`, when the host hid it | See below |

`Reps` otherwise **survives** as each entry's starting repetition count. The exception is a
live `StimPlayer` whose host has hidden the Reps control (`ControlVisibility.Reps` false,
which `mabr.ui.App` does). A hidden control means the number is `StimPlay`'s default of 20
rather than anyone's choice, and 20 sweeps is not an ABR, so it is imported as `0` (no
opinion) and `Schedule.startingRepetitions` supplies 512. A bare `StimType` also imports
with no opinion. A `.spl` read from disk carries no such tell and is taken at its word.

## Reading a `.spl` from disk

`readBank` loads the file as a plain `-mat` struct rather than going through
`stimgen.StimPlayer.load_bank`, which is a GUI method: it refreshes listboxes and reports
failures in a modal dialog instead of throwing. Two workarounds are kept deliberately:

- **The calibration is restored separately, in a `try`.** Each stimulus is rebuilt with
  `stimgen.StimType.fromStruct` *without* its calibration, which is then reattached on
  its own. stimgen's `StimCalibration.loadobj` used to throw (fixed at the current
  submodule pin), and `fromStruct` calls it unconditionally. The split stays because the
  isolation is the point: on any `loadobj` failure, an older submodule checkout included,
  the item imports **uncalibrated** with a critical log line rather than making the whole
  bank unloadable.
- **`SoundLevel`, `Duration`, `WindowDuration`, `WindowFcn` are restored by hand.**
  `fromStruct` does not restore them (`load_bank` assigns them itself), so without this a
  bank would come back silently at class defaults, 60 dB and 100 ms.

A bank's `Reps` per item is read as given.

## Error identifiers

| Identifier | When |
|---|---|
| `mabr:stim:fromStimgen:unavailable` | The stimgen submodule is not on the path (message from `stimgenAvailable`) |
| `mabr:stim:fromStimgen:noFile` | A path was given and no such file exists |
| `mabr:stim:fromStimgen:badBank` | The file has no `Items`/`NItems`, so it is not a stimgen bank |
| `mabr:stim:fromStimgen:badSource` | `src` is none of the four accepted kinds |
| `mabr:stim:fromStimgen:emptyBank` | The source holds no stimuli |
| `mabr:stim:fromStimgen:multiObj` | A multi-object stimulus, which MABR does not yet split into presentations |
| `mabr:stim:fromStimgen:emptySignal` | A variant generated an empty signal |
| `mabr:stim:fromStimgen:calibrationRate` | A filter-type calibration was designed at a rate other than the DAC rate |

`calibrationRate` is a translation. stimgen's `apply_calibration` asserts a filter-type
calibration runs at the rate its FIR was designed at (`stimgen:util:filterRateMismatch`),
and its message suggests running the stimulus at the design rate, which MABR cannot do.
The MABR error keeps stimgen's as its cause and says what a MABR user can do instead:
recalibrate through **Settings ▸ Calibration…** (which measures this rig at the DAC rate),
or redesign the filter from the same calibration with
`design_filter(...,SampleRate=<DAC rate>)`. The lookup-table part of a calibration is in Hz
and volts and needs no re-measuring.

## `mabr.stim.stimgenAvailable`

```matlab
[tf, msg] = mabr.stim.stimgenAvailable()
```

[+mabr/+stim/stimgenAvailable.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/stimgenAvailable.m)
returns `true` when `stimgen.StimType` resolves as a class, meaning the
`external/stimgen` submodule has been initialized and is on the path. When it is `false`,
`msg` is an actionable line for a status bar or a disabled control's tooltip (run
`git submodule update --init`, then restart MABR).

stimgen is **optional**. MABR's contract is the plain struct array, and the `.mat` and demo
routes work without it, so nothing here belongs in `mabr.Config.RequiredToolboxes` and a
clone that never fetched the submodule must still launch. Its MATLAB floor (R2021a) is
below MABR's own, so presence is the only thing checked; there is no version gate.
`fromStimgen` asserts it first thing, and `mabr.ui.App` gates **Design…**, **Adopt bank**,
and **Settings ▸ Calibration…** on it.

## Usage

```matlab
cfg = mabr.Config;

t = stimgen.Tone;
t.Frequency  = [8000 16000];         % a vector expands into variants...
t.SoundLevel = [30 60];              % ...Cartesian, so this is 4 entries
set = mabr.stim.fromStimgen(t, cfg, AlternatePolarity=true);

P = set.paramTable();                % Frequency in kHz, Level in dB
disp(P.Names(P.Varying))

[cal, known] = set.isCalibrated();   % false, true: stated, and uncalibrated
```

A saved bank, with the calibration it was built against recorded:

```matlab
if mabr.stim.stimgenAvailable()
    set = mabr.stim.fromStimgen('C:\banks\threshold.spl', cfg, ...
        Calibration='C:\cal\rig2_2026-09.esgc');
end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Designing Stimuli]] — the designer, adopting a bank, and calibration
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — what it builds, and `fromFile`, which dispatches `.spl` here
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — what owns the ISI and order it drops
- [[mabr.stim.CalibrationAdapter|mabr.stim.CalibrationAdapter-Class-Reference]] — measuring this rig at the DAC rate
- [[mabr.stim.demoStimuli|mabr.stim.demoStimuli-Class-Reference]] — the stimgen-free test bank
- [[mabr.log.StimgenLogSink|mabr.log.StimgenLogSink-Class-Reference]] — where stimgen's own log lines go
- [[Stimulus Pipeline]] — the contract it satisfies
- [stimgen on GitHub](https://github.com/dstolz/stimgen)
