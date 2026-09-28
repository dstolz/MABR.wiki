# 💾 Data Model and File Formats

> **Track:** 🛠️ Developer · `+mabr/+data/` in memory, and every format MABR writes to disk.

## The in-memory model

Four types, layered, **no reference cycles**:

```mermaid
classDiagram
    class Session {
        <<handle>>
        +struct Subject
        +char OutputPath
        +double DACSampleRate
        +double ADCSampleRate
        +Block Blocks
        +SessionNotes Notes
        +addBlock()
        +noteRecord()
    }
    class Block {
        <<value>>
        +struct Stim
        +Recording ADC
        +struct Metrics
        +char StartTime
        +double SweepPolarity
        +logical TestMode
        +double AmplifierGain
        +struct Notes
        +computeMetrics()
    }
    class Recording {
        <<value>>
        +double SampleRate
        +single Data
        +double SweepOnsets
        +double SweepLength
        +FilterPolicy Filters
        +logical IsArtifact
        +ProcessedData
        +SweepData
        +CleanSweepData
        +SweepMean
        +designFilters()
        +withProcessed()
    }
    class SessionNotes {
        <<handle>>
        +ContextFcn
        +char JournalFile
        +add()
        +setFromLog()
        +writeJournal()
        +fromFile()
    }
    Session o-- Block : Blocks
    Block *-- Recording : ADC
    Session o-- SessionNotes : Notes
```

### `mabr.data.Recording` (value)

[[mabr.data.Recording|mabr.data.Recording-Class-Reference]] — one channel: `SampleRate`, `Data`, `SweepOnsets`, `SweepLength`, plus the dependent helpers that segment and measure (`SweepData`, `CleanSweepData`, `SweepMean`, `noisePower`, `SNR`, `RMS`). Ported from the legacy `abr.Buffer` but cycle-free — no parent back-reference; the decimation factor is passed explicitly.

**Filtering is explicit and opt-in.** A `mabr.FilterPolicy` lives in `Recording.Filters` — the same object the GUI edits and the live view applies, so what the operator watches and what a `Block` reports come off one set of corners. Nothing is filtered until `designFilters()` is called (at the Recording's own rate); before that, `ProcessedData` returns raw `Data`. `Data` is never filtered in place, and `io` saves `Data` — **a `.abr` is always the raw trace**. (The legacy code designed a filter and never applied it; this resolves that ambiguity in the opposite direction, on purpose.)

**`ProcessedData` is cached.** `designFilters()` runs the chain once into a private `Processed` trace, or **`withProcessed(x,policy)`** installs one filtered elsewhere — the DSP worker's, after checking the policy asks for the same chain. Assigning `Data` or `Filters` clears it. Every descriptive accessor starts from `ProcessedData`, and without the cache each of them ran `filtfilt` over the whole trace again: one finalized block cost five or six passes. `to_struct` and `io` never see it.

**`IsArtifact`** flags rejected sweeps, aligned with `SweepOnsets` — **not** with `SweepData`: a truncated run's last window is dropped from `SweepData`, so map through the `ValidSweeps` mask when pairing. Flagged sweeps are excluded from everything *descriptive* — `CleanSweepData` is the basis of `SweepMean`, the noise/SNR/RMS metrics, and `Block.computeMetrics` — while `SweepData` still returns every sweep, and nothing is ever removed from `Data`. With *every* sweep flagged, `SweepMean` is all-NaN (there is no mean to report) and viewers skip it.

**Units.** A `Recording` built by acquisition is in **volts at the electrodes**: the pipeline divides the recorded signal by `mabr.AudioSettings.AmplifierGain` (the linear V/V gain of an external amplifier; 1 = none, and always 1 in Test Mode) before anything else, so artifact thresholds are input-referred too once a gain is set. The ring buffer itself stays in converter units.

### `mabr.data.Block` (value)

[[mabr.data.Block|mabr.data.Block-Class-Reference]] — one condition's result: stimulus metadata + the `Recording` + computed metrics + start time + `SweepPolarity` (±1 per sweep, aligned with `ADC.SweepOnsets`), plus three facts about the session it came from: **`TestMode`** (the samples are the stimulus, not a subject — see [[Test Mode]]), **`AmplifierGain`** (the gain `ADC.Data` was divided by), and **`Notes`** (the rig notebook as it stood when the block was finalized).

### `mabr.data.Session` (handle)

[[mabr.data.Session|mabr.data.Session-Class-Reference]] — subject/device/rate configuration (`DACSampleRate` and `ADCSampleRate` copied from the Config it was built with), the block queue, and the array of completed `Block`s. An empty `OutputPath` is the record-without-saving route (which is exactly what the GUI's **Preview** uses). `Session.Notes` holds the notebook — never as a property default, since a handle default is evaluated once at class load and would be the *same* store in every `Session` — and `noteRecord()` is the safe accessor the writers use.

### `mabr.data.SessionNotes` (handle)

[[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — the **rig notebook**: timestamped free-text notes the operator writes while it is happening, then saved with the data. It is the data half of the notes component (`mabr.ui.Notes` is the view); any number of views can be open on one store because every change fires `NotesChanged`.

- **Stamped with where in the experiment, not just when.** A note committed during a run carries the run and the sweep count too — `[R02 S0128 09:17:05] ear plug slipped` — against `[09:03:11] impedance 3.2k` for one taken while nothing is acquiring. The context comes from `ContextFcn` (`AcqController.noteContext`), called inside a `try`: a stale controller costs a note its run number, not the note.
- **Saved whole into every file** — `ABR_Data.Notes`, `MABR_StimLog.Notes`, `View.Notes` in a `.torg` — rather than split across them, so no file depends on another and a session recovered from one surviving `.abr` still has its notebook.
- **Journalled as plain text.** Every commit rewrites the whole log to `JournalFile` (the `.notes` file below); `fromFile` reads one back. `setFromLog` is what the view's editable mode writes back: it re-parses `[stamp] text` line by line and keeps each surviving line's original record, claiming each old note at most once so two notes from the same second cannot collapse onto one.

## The file formats 📁

Every structured on-disk artifact is a **MATLAB v5 MAT-file with a distinctive extension**, holding a single named variable — load any of them with `load(file,'-mat')`. The one deliberate exception is the `.notes` journal.

| Extension | Variable | Written by | Contents |
| --- | --- | --- | --- |
| `.abr` | `ABR_Data` | `mabr.data.io.writeABR` | One condition's recording |
| `.stimlog` | `MABR_StimLog` | `mabr.data.io.writeStimLog` | One stimulation-only run's presentation record |
| `.notes` | — (plain UTF-8 text) | `mabr.data.SessionNotes` | The session's crash journal, rewritten on every commit |
| `.mabrcfg` | `MABRConfig` | `App.captureConfiguration` | A named GUI configuration (plain structs, restored defensively field-by-field) |
| `.torg` | `View` | `TraceOrganizer.saveView` | Waveforms + complete display state; markers as sample indices |
| `.esgc` | — | stimgen | A calibration (stimgen's format, not MABR's) |

`*.abr`, `*.stimlog`, `.runtime_data/`, `*.asv` are gitignored. `.runtime_data/` holds the ring buffer and the compute publish buffers; `.error_logs/` holds granary's daily logs (`error_log_<ddmmmyyyy>.txt`). Neither needs backing up.

### `ABR_Data` — the `.abr` contract

The offline pipeline reads **exactly** these fields; `verify_data_roundtrip` enforces the round trip. Treat a change here as a breaking change, not a test to update.

| Field | Contents |
| --- | --- |
| `ADC.SampleRate` | Hz, **post-decimation** — the Config's `ADCSampleRate` (12000 for the 192/96/48 kHz family, 11025 for the 44.1 kHz family) |
| `ADC.Data` | `single` column vector — the raw trace, in volts at the electrodes |
| `ADC.SweepOnsets` | indices into `ADC.Data`, recovered from recorded timing pulses |
| `ADC.SweepLength` | sweep window length, samples |
| `StartTime` | `yyyy-MM-dd'T'HH:mm:ss` char |
| `SIG.informativeParams` | cellstr of parameter names — the offline pipeline's grouping dimensions |
| `SIG.(param)` | one numeric value per informative param |
| `SIG.Label` | cellstr |

Always written in addition (the stock pipeline ignores them; analysis code can rely on their existence without testing):

| Field | Contents |
| --- | --- |
| `ADC.SweepPolarity` | `+1`/`−1` per sweep, aligned with `SweepOnsets`. Decimation moves onsets but never changes their count, so this passes through untouched |
| `ADC.IsArtifact` | logical per sweep — acquisition's verdict, overridable offline |
| `ADC.AmplifierGain` | the external amplifier gain `ADC.Data` was divided by (`Data*AmplifierGain` recovers the converter samples); `1` when none was set |
| `TestMode` | **top level**, logical — `true` when the file came out of [[Test Mode]]. Always present, `false` for an ordinary run: a field that appeared only sometimes would leave offline code guessing, and the guess that a missing field means "real data" is the wrong way round |
| `Notes` | **top level**, struct array — the rig notebook, whole; `1x0` when nothing was noted |
| `SIG.alternatePolarity` | `0`/`1` — how the condition was *run* |
| `SIG.StimClass` / `VariantIndex` / `Calibrated` / `CalibrationTime` / `LevelScale` | provenance — how the waveform was *made* |
| `SoftwareVersion` / `DataVersion` / `DecimationFactor` / `DAC.SampleRate` | provenance — what wrote the file |

None of the extras appear in `informativeParams`, deliberately: they describe how a condition was run or made, not *which condition it is*, and everything in that list becomes a grouping dimension offline. `TestMode` and `Notes` sit at the top level rather than under `SIG` for the same reason — they are facts about the session and must never be read as stimulus parameters.

**Decimation.** Finalization (`mabr.compute.Pipeline.finalize`, in whichever process does the DSP) resamples the whole raw block from the DAC rate to `Config.ADCSampleRate` and divides the onsets by `decimationFactor`, floored at 1; the resulting `Recording` carries `DecimationFactor = 1` and `io.writeABR` saves it as-is. `io.buildStruct` can also decimate at save time when handed a `Recording` still at the DAC rate — preserved exactly from the legacy writer: `resample(Data,1,df)`, `round(SweepOnsets/df)` floored at 1 (an onset below `df/2` would otherwise round to index 0), `ADC.SampleRate = SampleRate/df`. Both routes produce the same file; never apply both.

**Filenames** (`mabr.data.io.buildFilename`) match the offline regex when the metadata carries `Frequency` (kHz) and `Level` (dB):

```
SUBJ_ID_<id>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

Frequency's decimal point becomes `_`; without `Frequency`/`Level` the name falls back to the stimulus `ID`. Subject IDs not starting with `SUBJ` are prefixed; digits are preferred, with a sanitized-name fallback for purely alphabetic IDs (stripping non-digits once collapsed every such subject onto one filename). The `.abr`, `.stimlog` and `.notes` filename builders share one `subjectToken`, so a session's files sort together whatever it wrote.

**Reading back:** `mabr.data.io.importLegacy(file)` reads both new files and legacy `ABR_Data` structs (including sigProp-style `SIG` where each param is a struct with `.Value`, unwrapped to numerics; pre-polarity files import as all `+1`; `ADC.AmplifierGain` is read back when present). It silences the "Unrecognized device" warning a legacy file's serialized `audioPlayerRecorder` raises on load (`io.quietDeviceWarnings`), and throws `mabr:data:io:noABRData` on anything that is not an `.abr`. It returns a fully formed `Block`, unfiltered — call `designFilters()` on its `ADC` to apply a chain. For whole-session reprocessing, see [[Offline Analysis Classes]].

### `MABR_StimLog` — the `.stimlog`

The stimulation-only counterpart of finalization (`AcqController.log_stim_run` → `io.buildStimLog`/`writeStimLog`), one file per run, named `<subject>_StimLog_Run<k>_<yyMMdd'T'HHmmss>.stimlog`. It holds every presentation in play order plus the context needed to use it:

| Field | Contents |
| --- | --- |
| `Mode` / `Recorded` | `'stimulation-only'` / `false` |
| `Run` / `NumRuns` / `Complete` / `StopReason` | where the run sits in the plan and how it ended |
| `DAC` | `SampleRate`, `PlayerChannels`, `StreamedSamples`, `StreamedSeconds` |
| `Presentation` | `Strategy` (e.g. `custom: my_ordering`), `ISIMode`, `ISI`, `ISIRange`, `SilencePad` |
| `Sequence` | parallel arrays, one element per presentation: `Order`, `StimulusIndex`, `ID`, `Polarity`, `OnsetSample`, `OnsetTime`, `Presented` — `struct2table(S.Sequence)` reads as a log on the spot |
| `NumPlanned` / `NumPresented` | the plan and what went out |
| `Stimuli` | per stimulus: `Index`, `ID`, `SIG` (flattened exactly as a `.abr`'s is), `NumPresented` |
| `Notes` | the rig notebook — for a stimulation-only session, the **only** place it is saved |

Onsets come from `renderSpec`'s `ExpectedOnsets` (there is no input to recover them from), made honest about early stops by the worker's `'streamed'` count (`Engine.LastStream`): a run cut short writes the *whole plan* with unreached presentations flagged `Presented = false` — never a truncated list, never a lie. `BlockSaved` fires for the file (the event means "a file was written"; the extension says which kind), and `Schedule.recordRun` gets the presented counts, so the plan's bookkeeping drives itself to `SchedComplete` exactly as a recorded session would.

### `.notes` — the crash journal

Plain UTF-8 text, one `[stamp] note` per line under a `%`-commented header, named `<subject>_Notes_<yyMMdd'T'HHmmss>.notes` (stamped with when the *session* started — one journal per session, rewritten, not one per note) and written into the output folder. **Deliberately not a MAT-file**: the reason the journal exists is to survive a crash, and a format needing MATLAB to read it is the wrong one for that. The structured copy lives in every `.abr`/`.stimlog`/`.torg` the session wrote. A **Preview** gets no journal, since writing no files at all is what Preview means.

### `.mabrcfg` — configurations

A deliberately named, reloadable snapshot of everything the GUI owns — distinct from each policy's automatic `loadPrefs`/`savePrefs` "last used" memory. Captured as **plain structs** so files survive class evolution, applied defensively field-by-field:

| Field(s) | Contents |
| --- | --- |
| `FormatVersion` / `Saved` | the file's own bookkeeping |
| `Subject` / `OutputPath` | the Session panel |
| `StimulusSource` / `Reps` | the bank's provenance (`StimulusSet.Source`) and per-stimulus repetition counts, by ID |
| `Strategy` / `StrategyCustomFile` / `StrategyCustomName` | the presentation strategy — a custom one **by file**, so it re-resolves next session |
| `Advance` / `CorrThreshold` / `AdvanceCustomFile` / `AdvanceCustomName` | the advance criterion, likewise |
| `ISIRandom` / `ISI_ms` / `ISIMin_ms` / `ISIMax_ms` | the ISI settings |
| `Artifacts` / `Filters` / `Audio` / `Views` | the four policies' `toStruct` forms (`ArtifactPolicy`, `FilterPolicy`, `AudioSettings`, `ViewPolicy`) |
| `LiveView` / `Analysis` / `WindowPos` | what the screen looked like: the live view's display settings, the analysis windows' look, every remembered window position |

Subtleties: saved repetition counts are re-matched to a reloaded bank **by stimulus ID**, not position; a bank or custom-function file that has moved leaves what is loaded in place and says so; and a restored Strategy that intermixes always wins over a saved correlation-threshold Advance (the enable-gate runs first), because early-stop is meaningless for an intermixed run, configuration or not.

**The same snapshot is what MABR recalls with no file involved.** `App.saveLastSession` writes `captureConfiguration` to the pref `MABR`/`LastSession` at every **Start** (a MATLAB that never closes cleanly would otherwise leave nothing behind) and again when the window closes; `App.restoreLastSession`, last in the constructor, applies it through the same `applyConfiguration` when **Restore settings from last session** is on (the default). The snapshot is written whether or not that preference is on — it decides what happens on the way *in*.

### `.torg` — trace organizer views

A `View` struct holding the waveforms plus the complete display state, so a view reloads exactly as saved; markers are stored as sample indices so they survive rescaling. The current `FileVersion` is 4: version 3 added `View.Notes`, version 4 the error-band settings (and each trace's sweeps, so the statistic can be changed after a load). Older files simply lack the fields and load as before.

## The metrics that feed the model 📏

All in `+mabr/+metrics/`, all pure: `find_timing_onsets` (0.1 threshold), `extract_sweeps` (explicit cursor), `partition_corr` (the advance criterion & live `r`), `mean_pairwise_corr`, `snr`, `rms_metric`, `find_peaks` (prominence-ranked, feeds the Trace Inspector), `detect_artifacts` (`voltage` = any |sample| > thr; `rms` = sweep RMS > thr), `error_band` / `band_from_stats` / `band_edges` (SD/SEM/CI bands from sweeps or from statistics), `t_quantile` (a toolbox-free Student-t inverse CDF), and `alignment_report` (recovered onsets against the plan). `+metrics/+online` holds the per-condition metrics the [[Online Analysis]] window plots. `mabr.compute.Pipeline`, `Block.computeMetrics` and the online metrics call the same functions — live and final numbers cannot disagree.

---

⬅️ [[Stimulus Pipeline]] · ➡️ Next: [[Extending MABR]]
