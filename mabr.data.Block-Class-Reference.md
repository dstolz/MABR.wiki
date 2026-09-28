# `mabr.data.Block` Class Reference

Member-by-member reference for one stimulus condition's acquired result:
[+mabr/+data/Block.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bdata/Block.m).

For what a Block becomes on disk, read [[Data Model and File Formats]].

## Table of contents

- [Class diagram](#class-diagram)
- [One run is not one block](#one-run-is-not-one-block)
- [What a block says about itself](#what-a-block-says-about-itself)
- [Properties](#properties)
- [Dependent properties](#dependent-properties)
- [Methods](#methods)
- [The `Stim` struct](#the-stim-struct)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`<<value>>` marks a value class: every method that changes it returns the changed copy.

```mermaid
classDiagram
    class Block {
        <<value>>
        +Stim = struct()
        +ADC
        +Timing
        +Metrics = struct()
        +StartTime = ''
        +SweepPolarity = []
        +Notes = 0x0 note struct
        +TestMode = false
        +AmplifierGain = 1
        +NumSweeps
        +Label
        +Block(stim, adc, startTime)
        +computeMetrics()
    }

    class Recording {
        <<value>>
        +SampleRate
        +Data
        +SweepOnsets
        +IsArtifact
        +CleanSweepData
        +SweepMean
    }

    Block *-- Recording : ADC (signal)
    Block *-- Recording : Timing (optional)
    Session o-- Block : Blocks
    AcqController ..> Block : assemble_blocks, one per stimulus
    io ..> Block : writeABR / importLegacy
    TraceOrganizer ..> Block : addBlock
    Block ..> SessionNotes : Notes is a toStruct snapshot
    Block ..> mabr_metrics : computeMetrics
```

## One run is not one block

A **run** is one continuous acquisition. A **block** is one stimulus condition's result.
Under a blocked strategy those coincide; under an intermixed one they do not.

```mermaid
flowchart LR
    R["one intermixed run<br/>A B C A B C …"] --> F["AcqController.finalize_run<br/>de-interleave by StimulusIndex"]
    F --> B1["Block: A"]
    F --> B2["Block: B"]
    F --> B3["Block: C"]
    B1 --> A1[A.abr]
    B2 --> A2[B.abr]
    B3 --> A3[C.abr]
```

So the on-disk unit stays **one file per condition** however the run was ordered.
A homogeneous run saves the continuous trace; an intermixed one saves each stimulus's
sweep windows concatenated (`AcqController.compact_sweeps`) rather than *N* copies of a
shared trace.

A stimulation-only run builds **no** Block at all — there is nothing recorded to put in
one. It writes a `.stimlog` instead; see [[mabr.data.io|mabr.data.io-Class-Reference]].

## What a block says about itself

Three properties exist because a finalized block must be readable on its own, months later,
with no knowledge of the settings in force when it was made. `AcqController.assemble_blocks`
fills all three at the source, and `mabr.data.io` writes each of them into the `.abr`:

| Property | Why it is on the block | In the `.abr` |
|---|---|---|
| `TestMode` | A Test Mode block has the same shape, metrics, and filename as a real one. A file that cannot say it holds the **stimulus** rather than a subject is a file waiting to be analysed as data | `ABR_Data.TestMode` (top level, always written) |
| `AmplifierGain` | `ADC.Data` has already been **divided** by the external amplifier gain (`mabr.AudioSettings.AmplifierGain`), so the data are volts at the electrodes. Multiply back for converter units | `ABR_Data.ADC.AmplifierGain` (always written; `1` = none) |
| `Notes` | The session's rig notebook **as it stood when this block was finalized** — a plain struct array, never the handle store, because a value should not carry a live reference that keeps changing under a saved result | `ABR_Data.Notes` (top level, always written) |

`Notes` is taken at finalization rather than at write time because a Block reaches the
viewers through `BlockReady` whether or not the session is saving.

## Properties

| Property | Type / default | Meaning |
|---|---|---|
| `Stim` | `(1,1) struct`, `struct()` | External stimulus metadata — see [below](#the-stim-struct) |
| `ADC` | `(1,1) mabr.data.Recording` | The recorded signal channel |
| `Timing` | `(1,1) mabr.data.Recording` | The recorded timing channel (optional) |
| `Metrics` | `(1,1) struct`, `struct()` | Computed metrics, filled by `computeMetrics` |
| `StartTime` | `(1,:) char` | ISO-ish timestamp (`yyyy-MM-dd'T'HH:mm:ss`) of the run this came from. The constructor stamps *now* when none is given |
| `SweepPolarity` | `(1,:) double`, `[]` | +1 / −1 per sweep, aligned element-for-element with `ADC.SweepOnsets` |
| `Notes` | `struct`, 0×0 with fields `Stamp`, `Text`, `Time`, `Elapsed`, `Run`, `NumRuns`, `Sweep`, `Source`, `Edited` | The rig notebook snapshot (`mabr.data.SessionNotes.toStruct`) |
| `TestMode` | `(1,1) logical`, `false` | True when the block came out of Test Mode — no device in the path, the stimulus copied straight into the acquisition buffer |
| `AmplifierGain` | `(1,1) double`, `1` | The external amplifier gain `ADC.Data` was already divided by |

`SweepPolarity` is all `+1` unless the entry set `alternatePolarity`. It is written to
the `.abr` as `ADC.SweepPolarity` so offline analysis can separate the two polarities —
which is the whole point of alternating them.

## Dependent properties

| Property | Meaning |
|---|---|
| `NumSweeps` | `numel(ADC.SweepOnsets)` — **every** onset, including one whose window runs off the end of a truncated run. `ADC.NumSweeps` counts only the windows that fit |
| `Label` | `Stim.Meta.Label` when present, otherwise `{}` |

## Methods

| Method | What it does |
|---|---|
| `Block(stim,adc,startTime)` | Construct. Every argument is optional; an empty or missing `startTime` stamps the current time |
| `computeMetrics()` | Fill `Metrics` with `corr`, `rms`, `snr` over the clean ADC sweeps. **Value class — reassign** |

`computeMetrics` uses the tested `mabr.metrics` functions as the single source of truth —
`mean_pairwise_corr`, `rms_metric`, `snr` — and computes over `ADC.CleanSweepData`:
**artifact sweeps are excluded**. They stay in the Recording and in the saved file, but a
metric meant to describe the response should not be dominated by sweeps already judged not
to hold one. `CleanSweepData` does that mapping once, which is why this and `Recording`'s
own `SweepMean`/`SNR` cannot disagree about which sweeps count.

With fewer than two clean sweeps there is nothing to correlate: `Metrics` becomes
`corr = 0`, `rms = NaN`, `snr = NaN`.

## The `Stim` struct

`Stim` is `struct('Meta',…,'SampleRate',…)`, where `Meta` comes from
`mabr.stim.StimulusSet.meta(i)` and `SampleRate` is the bank's DAC rate:

| Inside `Meta` | Role |
|---|---|
| the stimulus `ID` | names the condition |
| `alternatePolarity` | how the condition was presented — carried through so offline analysis has it |
| every passthrough field the external package supplied | carried through untouched |
| `informativeParams` | which of those identify the condition — becomes a **grouping dimension** offline |
| `Label` | drives display and the filename |

Nothing here is interpreted by MABR beyond those names, which is what lets a stimulus
package add parameters without MABR changing. See [[Stimulus Pipeline]].

## Usage

```matlab
stim = struct('Meta', stimuli.meta(3), 'SampleRate', stimuli.SampleRate);
blk  = mabr.data.Block(stim, rec);         % StartTime = now
blk.SweepPolarity = pol;
blk.AmplifierGain = 1000;                  % rec.Data already divided by it
blk.Notes         = session.noteRecord();
blk = blk.computeMetrics();                % value class — reassign

fprintf('%s: %d sweeps (%d rejected), r = %.2f\n', ...
    blk.Stim.Meta.ID, blk.ADC.NumSweeps, blk.ADC.NumArtifacts, blk.Metrics.corr);

plot(blk.ADC.TimeVector*1e3, blk.ADC.SweepMean*1e6);

ffn = mabr.data.io.writeABR(blk, outputPath, session.Subject.ID);
```

Blocks arrive at a viewer through `AcqController`'s `BlockReady` event:

```matlab
lh = event.listener(controller,'BlockReady', @(~,e) org.addBlock(e.Info.block));
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.data.Recording|mabr.data.Recording-Class-Reference]] — what `ADC` and `Timing` are
- [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — the notebook `Notes` is a snapshot of
- [[mabr.data.Session|mabr.data.Session-Class-Reference]] — what collects them
- [[mabr.data.io|mabr.data.io-Class-Reference]] — how one becomes a `.abr`
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — `finalize_run` / `assemble_blocks`, which build them
- [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — `Testing` and `AmplifierGain`
- [[Test Mode]], [[Data Model and File Formats]], [[Stimulus Pipeline]]
