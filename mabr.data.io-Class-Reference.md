# `mabr.data.io` Class Reference

Member-by-member reference for every file MABR writes and reads:
[+mabr/+data/io.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bdata/io.m).

For the file contents in prose, read [[Data Model and File Formats]]; for what consumes them,
[[Analyzing Your Data]].

## Table of contents

- [Class diagram](#class-diagram)
- [A static-only class](#a-static-only-class)
- [Public static methods](#public-static-methods)
- [Who decides "record without saving"](#who-decides-record-without-saving)
- [The `.abr` contract](#the-abr-contract)
- [Filenames](#filenames)
- [Reading a file back](#reading-a-file-back)
- [The `.stimlog`](#the-stimlog)
- [Private static helpers](#private-static-helpers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class io {
        <<static only>>
        +writeABR(block, outputPath, baseName)$
        +writeStimLog(info, outputPath, baseName)$
        +buildStimLog(info)$
        +buildStimLogFilename(info, baseName)$
        +buildNotesFilename(subject, startTime)$
        +buildStruct(block)$
        +buildSIG(block)$
        +buildFilename(block, baseName)$
        +quietDeviceWarnings()$
        +importLegacy(ffn)$
        #subjectToken(subj)$
        #getdef(s, f, d)$
        #noteRecord(notes)$
        #plainValue(x)$
        #startTimeChar(t)$
        #timestampToken(startTime)$
    }

    AcqController ..> io : writeABR, writeStimLog
    Session ..> io : saveBlock
    App ..> io : buildNotesFilename
    io ..> Block : buildStruct reads / importLegacy returns
    io ..> SessionNotes : noteRecord, emptyRecord
    analysis_Session ..> io : quietDeviceWarnings
    io ..> abr_analysis : ABR_Data struct it reads
```

What each entry point produces:

```mermaid
flowchart LR
    B[Block] --> W1["writeABR"] --> A[".abr — one ABR_Data struct"]
    I["run plan + stream report"] --> W2["writeStimLog"] --> L[".stimlog — one MABR_StimLog struct"]
    A2[".abr, legacy or new"] --> IL["importLegacy"] --> B2[Block]
    SUB["subject + session start"] --> NF["buildNotesFilename"] --> N[".notes name — plain text, written by SessionNotes"]
```

## A static-only class

`mabr.data.io` is never instantiated. It is a namespace with a `classdef` around it, so
every entry point is `mabr.data.io.something(...)`. There is no state to carry: each call
takes what it needs and returns a path or a struct.

MABR's data files are **MATLAB v5 MAT-files with a distinctive extension**, loaded the
same way — with one deliberate exception:

| Extension | Holds | Written by |
|---|---|---|
| `.abr` | one `ABR_Data` struct | `writeABR` |
| `.stimlog` | one `MABR_StimLog` struct (`Notes` included) | `writeStimLog` |
| `.torg` | a trace-organizer view | `mabr.ui.TraceOrganizer.saveView` |
| `.mabrcfg` | one `MABRConfig` struct | `mabr.ui.App` File ▸ Save Configuration… |
| `.notes` | **plain UTF-8 text**, not a MAT-file — a crash journal that needs MATLAB to read is not a crash journal | `mabr.data.SessionNotes.writeJournal`, named by `buildNotesFilename` |

```matlab
S = load(file,'-mat');     % every MAT-file above
```

## Public static methods

| Method | Returns | What it does |
|---|---|---|
| `writeABR(block,outputPath,baseName)` | full path | Write one `Block` to an offline-compatible `.abr`. `outputPath` defaults to **`pwd`** and is created if missing; `baseName` defaults to `''` |
| `writeStimLog(info,outputPath,baseName)` | full path, or `''` | Write one run's stimulation sequence to a `.stimlog`. Returns `''` and writes nothing when `outputPath` is empty |
| `buildStimLog(info)` | `MABR_StimLog` struct | Assemble the log from a run's plan and what the worker reported going out |
| `buildStimLogFilename(info,baseName)` | filename | `<SUBJ_ID_n>_StimLog_Run<k>_<yyMMdd'T'HHmmss>.stimlog` |
| `buildNotesFilename(subject,startTime)` | filename | `<SUBJ_ID_n>_Notes_<yyMMdd'T'HHmmss>.notes`, stamped with when the **session** started — one journal per session, rewritten, not one per note |
| `buildStruct(block)` | `ABR_Data` struct | The offline-compatible struct, decimated |
| `buildSIG(block)` | `SIG` substruct | Flatten stimulus metadata into plain-numeric params |
| `buildFilename(block,baseName)` | filename | Matches the offline pipeline's default regex |
| `quietDeviceWarnings()` | `onCleanup` | Silence `audio:audioPlayerRecorder:invalidDevice` for as long as you hold the result |
| `importLegacy(ffn)` | `Block` | Load a legacy **or new** `ABR_Data` file into the new model |

## Who decides "record without saving"

An empty output folder means *record without saving* — the Preview path — but the two
writers treat it differently, and the difference matters if you call them yourself:

| Writer | Empty `outputPath` |
|---|---|
| `writeStimLog` | Returns `''`, writes nothing |
| `writeABR` | Writes to **`pwd`** |

`mabr.ui.AcqController` therefore checks `Session.OutputPath` itself before calling either,
and that check is the one [[mabr.data.Session|mabr.data.Session-Class-Reference]]'s
Preview convention actually rests on.

## The `.abr` contract

The **unchanged** `abr_analysis/` pipeline reads exactly these fields
(see `parseABRFiles.m` and `extractABRResponses.m`):

| Field | Meaning |
|---|---|
| `ABR_Data.ADC.SampleRate` | Hz, **post-decimation** |
| `ABR_Data.ADC.Data` | `single` vector |
| `ABR_Data.ADC.SweepOnsets` | indices into `ADC.Data` |
| `ABR_Data.StartTime` | datetime-parseable (`yyyy-MM-dd'T'HH:mm:ss`) |
| `ABR_Data.SIG.informativeParams` | cellstr of parameter names |
| `ABR_Data.SIG.(param)` | numeric, one per informative param |
| `ABR_Data.SIG.Label` | cellstr; also drives the filename. Falls back to `informativeParams` when the stimulus has no `Label` |

Further fields are **always written**, so offline code can read them unconditionally
rather than test for them — and every one is kept **out of** `informativeParams`, so none
ever becomes a grouping dimension:

| Field | Meaning |
|---|---|
| `ABR_Data.ADC.SweepPolarity` | +1 / −1, one per `SweepOnsets` entry (all +1 if the block's count does not match) |
| `ABR_Data.ADC.IsArtifact` | logical per sweep — which sweeps acquisition rejected. Flagged samples are **not** removed from `ADC.Data` |
| `ABR_Data.ADC.AmplifierGain` | the external amplifier gain `ADC.Data` was already divided by, so `Data` is volts at the electrodes; `1` = none. `Data*AmplifierGain` recovers converter units |
| `ABR_Data.ADC.SweepLength` | the sweep window, in samples at the saved rate |
| `ABR_Data.SIG.alternatePolarity` | 0/1, whether the condition alternated |

Two ride at the **top level** rather than under `SIG`, because anything under `SIG` risks
being read as a stimulus parameter:

| Field | Meaning |
|---|---|
| `ABR_Data.Notes` | The whole rig notebook as of finalization — a `1×0` struct with the right fields when nothing was noted. See [[mabr.data.SessionNotes\|mabr.data.SessionNotes-Class-Reference]] |
| `ABR_Data.TestMode` | `true` when the samples **are the stimulus**, copied into the acquisition buffer in Test Mode, rather than a recording of a subject. `false` for an ordinary run — never absent, because the guess that a missing field means "real data" is exactly the wrong way round. See [[Test Mode]] |

Provenance extras the offline pipeline ignores:

| Field | Meaning |
|---|---|
| `ABR_Data.SoftwareVersion`, `DataVersion` | from `mabr.Config` |
| `ABR_Data.DecimationFactor` | the `df` applied below |
| `ABR_Data.DAC.SampleRate` | the stimulus rate, when `Block.Stim` carries one |
| `ABR_Data.SIG.StimClass`, `VariantIndex`, `Calibrated`, `CalibrationTime`, `LevelScale` | how the waveform was made, copied when present. `LevelScale` appears only on an **uncalibrated** stimgen bank and is itself the tell that `Level` is dB relative to the bank's loudest entry, not dB SPL — see [[mabr.stim.fromStimgen\|mabr.stim.fromStimgen-Class-Reference]] |

`verify_data_roundtrip` in the [[Verification Suite]] confirms the round trip.

### Save-time decimation

Preserved exactly as the legacy `save_abr_data` did it, where `df` is
`Recording.DecimationFactor`:

```
ADC.Data        = resample(Data, 1, df)
ADC.SweepOnsets = max(1, round(SweepOnsets / df))
ADC.SampleRate  = SampleRate / df
ADC.SweepLength = max(1, round(SweepLength / df))
```

`max(1,…)` because an onset below `df/2` would otherwise round to `0`, which is not a
valid index into `ADC.Data`. With `df = 1` — what `AcqController` builds, since the
pipeline has already resampled — everything is written as is.

> 🔑 **`Data` is written raw.** `mabr.FilterPolicy` never touches `Recording.Data`, and the
> Recording's filtered-trace cache is never serialized, so no display filter setting can
> reach a `.abr` file. The offline pipeline filters the same raw samples with its own
> choices.

## Filenames

Built to match the pipeline's default regex when `Frequency`/`Level` are present:

```
SUBJ_ID_<id>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

`Frequency` and `Level` are printed with `%g` and `.` → `_`. Without both, the fallback is
`<subject>_<ID>_<time>.abr` through `matlab.lang.makeValidName`, using the stimulus `ID`
(far more legible than a joined `Label`), then the `Label`, then `block`. This is why
`mabr.stim.fromStimgen` renames stimgen's `SoundLevel` → `Level` and converts `Frequency`
Hz → kHz at import: the offline regex reads both by name **and unit**.

The subject stem comes from `baseName`, or `Stim.Meta.SubjectID` when `baseName` is empty.
All three filename builders — `.abr`, `.stimlog`, `.notes` — share one private
`subjectToken`, so a session's files sort together whatever it wrote:

| Subject given | Stem |
|---|---|
| empty | `SUBJ_ID_0` |
| already starts with `SUBJ` | unchanged |
| contains digits, e.g. `M42` | `SUBJ_ID_42` |
| no digits, e.g. `Alpha` | `SUBJ_ID_Alpha` (`makeValidName`) — stripping digits alone would have collapsed every such subject onto `SUBJ_ID_` |

## Reading a file back

`importLegacy(ffn)` loads `ABR_Data` (error `mabr:data:io:noABRData` if absent) and
rebuilds a Block. It holds `quietDeviceWarnings` for the duration of the load: legacy files
carry a serialized `audioPlayerRecorder`, and `load` reconstructing it warns once per file
that the rig's ASIO device is not on this machine — pure noise, since nothing reads that
object.

| From the file | Into the Block | When absent |
|---|---|---|
| `ADC.SampleRate`, `Data`, `SweepOnsets`, `SweepLength` | `ADC` (a `Recording` at the **saved** rate, `DecimationFactor = 1`) | `SweepLength` → `1` |
| `ADC.IsArtifact` | `ADC.IsArtifact` | no sweep rejected (files predate flagging) |
| `ADC.SweepPolarity` | `SweepPolarity` | all `+1` (fixed polarity) |
| `ADC.AmplifierGain` | `AmplifierGain` | `1` (files written before the setting were never scaled) |
| `SIG.informativeParams` + those params, `SIG.Label`, `SIG.alternatePolarity` | `Stim.Meta` — legacy `sigProp` structs unwrapped through `plainValue` | — |
| `DAC.SampleRate` | `Stim.SampleRate` | — |
| `StartTime` | `StartTime` | now |

> ⚠️ **`importLegacy` does not read `ABR_Data.Notes`, `ABR_Data.TestMode`, or the `SIG`
> provenance extras back.** A re-imported Block has `TestMode = false` and an empty
> `Notes`. Read those fields straight from the loaded struct when you need them —
> `mabr.analysis.Session` does exactly that for `TestMode`.

To load `.abr` files yourself without the warning noise, hold the guard for the scope of
the load:

```matlab
quiet = mabr.data.io.quietDeviceWarnings(); %#ok<NASGU>
S = load(ffn,'-mat');                      % previous warning state restored on exit
```

## The `.stimlog`

The other output this class produces, and the **only** one a stimulation-only session
writes (`mabr.AudioSettings.StimulationOnly`). There is no recording to put in a `.abr`,
but what was played, in what order, with what polarity, and at what time is still the
experimental record — and on a rig where something else does the recording it is the only
thing that can align the two. `mabr.ui.AcqController.log_stim_run` fills `info` in.

`Sequence` is **parallel arrays, one element per presentation in play order**, so it reads
as a log on the spot:

```matlab
S = load('...stimlog','-mat');
struct2table(S.MABR_StimLog.Sequence)
```

| `Sequence` field | Meaning |
|---|---|
| `Order` | position in the run |
| `StimulusIndex`, `ID` | which stimulus |
| `Polarity` | +1 / −1 applied there |
| `OnsetSample` | index into the run's play matrix (**silence pad included**) |
| `OnsetTime` | `(OnsetSample−1)/SampleRate` — seconds from the first sample of the run |
| `Presented` | did it actually go out? `OnsetSample <= StreamedSamples` |

`OnsetTime` is also the moment the timing pulse for that presentation went out on the
timing output channel — so a system recording elsewhere aligns on the pulse and reads the
label here.

> ⚠️ **`Presented` is the honest part.** A run stopped early (Advance, Abort, or a Kill)
> emits only part of its matrix. The plan is written **whole and flagged** rather than
> truncated, so the file records both what was intended and what occurred. The count comes
> from `mabr.acq.Engine.LastStream`; with no `StreamedSamples` given, every presentation is
> taken as presented.

The rest of `MABR_StimLog`:

| Field | Meaning |
|---|---|
| `SoftwareVersion`, `DataVersion` | from `mabr.Config` |
| `Mode`, `Recorded` | `'stimulation-only'`, `false` — named so nothing reading the file has to infer why there is no recording in it |
| `StartTime`, `Subject`, `Device` | the run's provenance |
| `Run`, `NumRuns` | where this run sits in the plan |
| `Complete`, `StopReason` | `StopReason` defaults to `'completed'`; `Complete` is `true` only then |
| `DAC` | `SampleRate`, `PlayerChannels` (default `[1 2]`), `StreamedSamples`, `StreamedSeconds` |
| `Presentation` | `Strategy` (e.g. `custom: my_ordering`), `ISIMode`, `ISI`, `ISIRange`, `SilencePad` |
| `NumPlanned`, `NumPresented` | counts over `Sequence` |
| `Notes` | the rig notebook, on the same terms as a `.abr`'s — and since a stimulation-only session writes no `.abr`, the **only** place its notes are saved |
| `Stimuli` | one entry per stimulus the run used: `Index`, `ID`, `SIG` (flattened by `buildSIG`, so parameters read exactly as in a recorded file), `NumPresented` |

The filename carries the **run index** rather than a condition, because a stimulation-only
run is not split per stimulus — there is nothing recorded to split.

`buildStimLog` reads `info` through the forgiving `getdef`, so a caller may omit any field
it has no opinion about. The fields it looks for: `SampleRate`, `StimulusIndex`,
`Polarity`, `OnsetSample`, `IDs`, `StimulusMeta`, `StreamedSamples`, `StartTime`,
`Subject`, `Device`, `Run`, `NumRuns`, `StopReason`, `PlayerChannels`, `Strategy`,
`ISIMode`, `ISI`, `ISIRange`, `SilencePad`, `Notes`.

## Private static helpers

| Method | Role |
|---|---|
| `subjectToken(subj)` | The `SUBJ_ID_<n>` filename stem, shared by `.abr`, `.stimlog`, and `.notes` — see [Filenames](#filenames) |
| `noteRecord(notes)` | Normalize the notebook for writing — a `1×N` struct array, or a `1×0` one with the same fields. Accepts the handle store **or** the struct array it produces, and **never throws**: a notebook that cannot be serialized must not cost the file the data in it |
| `getdef(s,f,d)` | Field `f` of `s` when present and non-empty, else `d` — the same forgiving contract `worker_loop`'s `getdef` uses on a render spec |
| `plainValue(x)` | Extract a plain numeric/char value, unwrapping a legacy `sigProp` struct (value in a `.Value` field) |
| `startTimeChar(t)` | `yyyy-MM-dd'T'HH:mm:ss`; empty means now |
| `timestampToken(startTime)` | `yyMMdd'T'HHmmss` for filenames; empty means now |

## Usage

```matlab
ffn = mabr.data.io.writeABR(blk, 'D:\data\M42', 'M42');

S = load(ffn,'-mat');
disp(S.ABR_Data.SIG.informativeParams)
if S.ABR_Data.TestMode, warning('This file is the stimulus, not a subject.'); end
v = S.ABR_Data.ADC.Data;                               % volts at the electrodes
raw = v * S.ABR_Data.ADC.AmplifierGain;                % converter units

blk2 = mabr.data.io.importLegacy('old_session_file.abr');
```

Read a stimulation log:

```matlab
S = load(logfile,'-mat');
T = struct2table(S.MABR_StimLog.Sequence);
head(T(~T.Presented,:))          % what the early stop cost
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Data Model and File Formats]] — every file MABR writes, in prose
- [[mabr.data.Block|mabr.data.Block-Class-Reference]] — the input to `writeABR`
- [[mabr.data.Recording|mabr.data.Recording-Class-Reference]] — `DecimationFactor`, `IsArtifact`
- [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — what `noteRecord` normalizes, and the `.notes` journal
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — `finalize_run` and `log_stim_run`
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]] — the offline reader that honours `TestMode`
- [[Test Mode]], [[Special Modes]], [[Analyzing Your Data]]
