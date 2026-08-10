# 💾 Data Model and File Formats

> **Track:** 🛠️ Developer · `+mabr/+data/` in memory, and every format MABR writes to disk.

## The in-memory model

Three types, layered, **no reference cycles**:

### `mabr.data.Recording` (value)

One channel: `SampleRate`, `Data`, `SweepOnsets`, `SweepLength`, plus the dependent helpers that segment and measure (`SweepData`, `SweepMean`, `noisePower`, `SNR`, `RMS`). Ported from the legacy `abr.Buffer` but cycle-free — no parent back-reference; the decimation factor is passed explicitly.

**Filtering is explicit and opt-in.** A `mabr.FilterPolicy` lives in `Recording.Filters`; nothing is filtered until `designFilters()` is called (at the Recording's own rate), after which the filtered trace is used consistently through `ProcessedData → SweepData → SweepMean`. `Data` is never filtered in place, and `io` saves `Data` — **a `.abr` is always the raw trace**. (The legacy code designed a filter and never applied it; this resolves that ambiguity in the opposite direction, on purpose.)

**`IsArtifact`** flags rejected sweeps, aligned with `SweepOnsets` — **not** with `SweepData`: a truncated run's last window is dropped from `SweepData`, so map through the `ValidSweeps` mask when pairing. Flagged sweeps are excluded from everything *descriptive* — `CleanSweepData` is the basis of `SweepMean`, the noise/SNR/RMS metrics, and `Block.computeMetrics` — while `SweepData` still returns every sweep, and nothing is ever removed from `Data`. With *every* sweep flagged, `SweepMean` is all-NaN (there is no mean to report) and viewers skip it.

### `mabr.data.Block` (value)

One condition's result: stimulus metadata + the `Recording` + computed metrics + start time + `SweepPolarity` (±1 per sweep, aligned with `ADC.SweepOnsets`).

### `mabr.data.Session` (handle)

Subject/device/rate configuration, the block queue, and the array of completed `Block`s. An empty `OutputPath` is the record-without-saving route (which is exactly what the GUI's **Preview** uses).

## The file formats 📁

Every on-disk artifact is a **MATLAB v5 MAT-file with a distinctive extension**, holding a single named variable. Load any of them with `load(file,'-mat')`.

| Extension | Variable | Written by | Contents |
| --- | --- | --- | --- |
| `.abr` | `ABR_Data` | `mabr.data.io.writeABR` | One condition's recording |
| `.stimlog` | `MABR_StimLog` | `mabr.data.io.writeStimLog` | One stimulation-only run's presentation record |
| `.mabrcfg` | `MABRConfig` | `App.captureConfiguration` | A named GUI configuration (plain structs, restored defensively field-by-field) |
| `.torg` | `View` | `TraceOrganizer.saveView` | Waveforms + complete display state; markers as sample indices |
| `.esgc` | — | stimgen | A calibration (stimgen's format, not MABR's) |

`*.abr`, `*.stimlog`, `.runtime_data/`, `*.asv` are gitignored.

### `ABR_Data` — the `.abr` contract

The offline pipeline reads **exactly** these fields; `verify_data_roundtrip` enforces the round trip. Treat a change here as a breaking change, not a test to update.

| Field | Contents |
| --- | --- |
| `ADC.SampleRate` | Hz, **post-decimation** (12000 by default) |
| `ADC.Data` | `single` column vector — the raw trace |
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
| `SIG.alternatePolarity` | `0`/`1` — how the condition was *run* |
| `SIG.StimClass` / `VariantIndex` / `Calibrated` / `CalibrationTime` | provenance — how the waveform was *made* |

None of the extras appear in `informativeParams`, deliberately: they describe how a condition was run or made, not *which condition it is*, and everything in that list becomes a grouping dimension offline.

**Decimation at save time** (preserved exactly from the legacy writer): `resample(Data,1,df)`, `round(SweepOnsets/df)` floored at 1 (an onset below `df/2` would otherwise round to index 0), `ADC.SampleRate = SampleRate/df`.

**Filenames** (`mabr.data.io.buildFilename`) match the offline regex when the metadata carries `Frequency` (kHz) and `Level` (dB):

```
SUBJ_ID_<id>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

Frequency's decimal point becomes `_`; without `Frequency`/`Level` the name falls back to the stimulus `ID`. Subject IDs not starting with `SUBJ` are prefixed; digits are preferred, with a sanitized-name fallback for purely alphabetic IDs (stripping non-digits once collapsed every such subject onto one filename). `.abr` and `.stimlog` filename builders share one `subjectToken`, so a session's files sort together whatever it wrote.

**Reading back:** `mabr.data.io.importLegacy(file)` reads both new files and legacy `ABR_Data` structs (including sigProp-style `SIG` where each param is a struct with `.Value`, unwrapped to numerics; pre-polarity files import as all `+1`). Throws `mabr:data:io:noABRData` on anything else.

### `MABR_StimLog` — the `.stimlog`

The stimulation-only counterpart of `finalize_run` (`AcqController.log_stim_run` → `io.buildStimLog`/`writeStimLog`): every presentation in play order — stimulus index and ID, polarity, onset sample and time — plus the bank's parameters flattened exactly as a `.abr`'s `SIG` is, and the schedule settings behind them. `Sequence` is parallel arrays, one element per presentation: `struct2table(S.Sequence)` reads as a log on the spot.

Onsets come from `renderSpec`'s `ExpectedOnsets` (there is no input to recover them from), made honest about early stops by the worker's `'streamed'` count (`Engine.LastStream`): a run cut short writes the *whole plan* with unreached presentations flagged `Presented = false` — never a truncated list, never a lie. `BlockSaved` fires for the file (the event means "a file was written"; the extension says which kind), and `Schedule.recordRun` gets the presented counts, so the plan's bookkeeping drives itself to `SchedComplete` exactly as a recorded session would.

### `.mabrcfg` — configurations

A deliberately named, reloadable snapshot of everything the GUI owns (subject/output, bank + per-stimulus repetitions, strategy/advance/ISI, artifact/filter/audio policies) — distinct from each policy's automatic `loadPrefs`/`savePrefs` "last used" memory. Captured as **plain structs** so files survive class evolution; applied defensively field-by-field. Two subtleties: saved repetition counts are re-matched to a reloaded bank **by stimulus ID**, not position; and a restored Strategy that intermixes always wins over a saved correlation-threshold Advance (the enable-gate runs first), because early-stop is meaningless for an intermixed run, configuration or not.

## The metrics that feed the model 📏

All in `+mabr/+metrics/`, all pure: `find_timing_onsets` (0.1 threshold), `extract_sweeps` (explicit cursor), `partition_corr` (the advance criterion & live `r`), `mean_pairwise_corr`, `snr`, `rms_metric`, `find_peaks` (prominence-ranked, feeds the Trace Inspector), `detect_artifacts` (`voltage` = any |sample| > thr; `rms` = sweep RMS > thr). `Block.computeMetrics` and the live tick call the same functions — live and final numbers cannot disagree.

---

⬅️ [[Stimulus Pipeline]] · ➡️ Next: [[Extending MABR]]
