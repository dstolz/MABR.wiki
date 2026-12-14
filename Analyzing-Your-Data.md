# 🔎 Analyzing Your Data

> **Track:** 🧑‍🔬 End user · What a `.abr` file holds, how to read one yourself, and the two offline routes from a folder of files to hearing thresholds.

## What you have after a session

One MAT-file per condition (the `.abr` extension is a naming convention, not a special format):

```matlab
a = load('SUBJ_ID_001_Frequency_8kHz_Level_60dB_260810T141812.abr','-mat');
D = a.ABR_Data;
```

| Field | Contents |
| --- | --- |
| `D.ADC.SampleRate` | Hz, the stored (analysis) rate: the device rate divided by a whole number. 12000 at 192, 96 or 48 kHz; 11025 for the 44.1 kHz family |
| `D.ADC.Data` | The **raw** recorded trace. Display filters never reach the file. In volts at the electrodes when an amplifier gain was set |
| `D.ADC.SweepOnsets` | Sample index of each stimulus onset, recovered from the recorded timing pulses. These are what actually happened, not what was planned |
| `D.ADC.SweepLength` | Sweep window length in samples |
| `D.ADC.SweepPolarity` | `+1`/`−1` per sweep (alternating-polarity conditions) |
| `D.ADC.IsArtifact` | Logical per sweep: what acquisition flagged. Yours to overrule |
| `D.ADC.AmplifierGain` | The external amplifier gain the trace was already divided by (1 when none was set) |
| `D.StartTime` | Timestamp |
| `D.SIG.*` | Stimulus metadata: `informativeParams`, the named parameters (`Frequency` in kHz, `Level` in dB, …), `Label`, `alternatePolarity`, and provenance (`StimClass`, `Calibrated`, `CalibrationTime`, and `LevelScale` on an uncalibrated stimgen bank) |
| `D.Notes` | The whole session notebook as it stood when this file was written ([[Viewing Your Data]]) |
| `D.TestMode` | `true` if this file came from [[Test Mode\|Test-Mode]]: the samples are the stimulus, not a subject |

`SweepPolarity`, `IsArtifact`, `AmplifierGain`, `Notes` and `TestMode` are **always written** (a fixed-polarity condition is all `+1`, an ordinary run is `TestMode = false`), so analysis code never has to test whether they exist.

> ⚠️ **Check `D.SIG.Calibrated` before trusting a level.** `false` means the bank behind this file was uncalibrated, so levels are relative, not dB SPL. When `D.SIG.LevelScale` is present, the levels were scaled relative to the bank's loudest entry: the spacing is right and the absolute value is not. See [[Designing Stimuli]].
>
> ⚠️ **Never analyze a `TestMode = true` file as data.** See [[Test Mode|Test-Mode]].

### Do-it-yourself averaging

```matlab
L  = D.ADC.SweepLength;
on = D.ADC.SweepOnsets;
S  = zeros(L, numel(on));
for k = 1:numel(on)
    S(:,k) = D.ADC.Data(on(k):on(k)+L-1);
end

keep = ~D.ADC.IsArtifact(:).';            % respect (or ignore) acquisition's verdict
abr  = mean(S(:,keep), 2);                % the classic alternating average

p    = D.ADC.SweepPolarity(:).';
cond = mean(S(:, keep & p==1),  2);       % condensation
rare = mean(S(:, keep & p==-1), 2);       % rarefaction
```

To read a file back into the app's own data model (this works for legacy files too) and view it in the Trace Organizer:

```matlab
block = mabr.data.io.importLegacy('file.abr');
to = mabr.ui.TraceOrganizer();
to.addBlock(block); to.show();
```

## From files to thresholds 🧭

**Most work goes through the Analysis App.** Type `MABRAnalysis` (or use **File ▸ Offline Analysis…** in MABR), open the study folder, and the window takes you from labelling timepoints through thresholds, peaks and study plots to tidy tables for R. Everything it does is one of the classes below, and **File ▸ Export Analysis Script…** writes the script that reproduces it. See [[The Analysis App|Analysis-App]].

![The Analysis App on the Series tab](images/analysis-series.png)

For scripts there are two routes:

Both routes read the same `.abr` files, rely on the same filename convention, and never need the acquisition app or any audio hardware:

| | 🧮 `mabr.analysis` classes | 🏭 `abr_analysis/` functions |
| --- | --- | --- |
| Status | **Recommended** for new work | Unchanged and still working |
| Shape | One `Session` object per folder; a study is your own loop | A chain of functions |
| Conditions | A table, any number of parameters | A `S{level,freq}` cell array |
| Artifacts | Flagged, never deleted; the rig's flags are read in | Removed |
| Polarity, Test Mode | Read / called out | Not read |
| Extra dependencies | None | `parfor_progress` (File Exchange); Statistics (`glm`) and Curve Fitting (`sigmoid`) toolboxes for those threshold models |
| Where | [[Offline Analysis Classes\|Offline-Analysis-Classes]] | Below |

The classes in five lines, for one session folder:

```matlab
s = mabr.analysis.Session("C:\data\abr_data\SUBJ-ID-1107\ABR_001");
s.segment(); s.reject(); s.detect(Seed=1);
s.estimateThresholds(Type="glm", FitTarget="binary");
s.plotGrid(); s.plotAudiogram();
```

Ready-to-edit scripts live in the repository's **`examples/`** folder: `quick_analysis.m` runs every session under a root and writes a combined `thresholds.csv`, and `curate_thresholds.m` walks a saved result for hand curation. Everything else, including what `Criterion` means and why an unreached threshold is `Inf`, is on [[Offline Analysis Classes|Offline-Analysis-Classes]].

## The function pipeline (`abr_analysis/`) 🏭

A **separate, function-based** batch pipeline that reprocesses saved `.abr` files for whole-study analysis: grid plots and permutation-test thresholds. It is not part of the acquisition app. The only link between them is the file format and the filename convention, and a test protects both.

The flow:

```text
getABRSessions
  → parseABRFiles            regex over filenames
  → extractABRResponses      load, filter, segment into sweeps by stimulus
  → rejectArtifacts          isoutlier across the whole session
  → filterABRData
  → plotABRGrid              frequency × level grid of averages
  → abrPermutationThreshold  statistically defined threshold (permtest)
      → abrPermutationThresholdCuration
```

It groups files by the parameters named in `SIG.informativeParams` and by the filename pattern:

```text
SUBJ_ID_<n>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

That is exactly what MABR writes, so a session folder can be analyzed as it is.

> ### ⚠️ Known bug: call the functions directly
>
> `batchABRAnalysis`, the top-level driver, calls `parseABRFiles`/`extractABRResponses` with **out-of-date positional arguments** and errors. This is known and deliberately left unfixed. Call the pipeline functions **directly, with name-value syntax**, instead of going through the driver. `abr_analysis/SCRATCH_BatchABRanalysis.m` is a working script to adapt.

Three more notes:

- The pipeline's artifact rejection (`rejectArtifacts`, `isoutlier` over a whole session) is independent of acquisition's per-sweep flags. They are different tools for different moments, and the flags are in the file if you want them.
- `extractABRResponses` drops sweeps whose window falls outside the trace, so its output columns do not always line up 1:1 with `SweepPolarity`. Segment from `ADC.Data`/`ADC.SweepOnsets` yourself (as above), or use the classes, when that pairing must hold.
- External dependency: `parfor_progress` (MATLAB File Exchange), needed by this pipeline only, not by the app or the classes.

## Stimulation-only runs: the `.stimlog` 📄

A [[stimulation-only|Special Modes]] session records nothing, so it writes no `.abr`. Instead each run produces one **`.stimlog`** (the same MAT-file convention): every presentation in play order with stimulus index and ID, polarity, onset sample and time, plus the bank parameters, the schedule settings, and the session notes. On a rig where another system does the recording, this is what lines the two records up:

```matlab
s = load('run.stimlog','-mat');
T = struct2table(s.MABR_StimLog.Sequence)   % one row per presentation
```

Runs cut short are honest: presentations that were never reached are flagged `Presented = false` rather than left out.

## The notes journal: `.notes` 📝

Alongside the data files, a real session also writes `<subject>_Notes_<timestamp>.notes`, a **plain-text** copy of the notebook rewritten on every note, so it survives a crash and opens in any text editor. The same notes are inside every `.abr` as `ABR_Data.Notes`. To read the journal back into MATLAB:

```matlab
notes = mabr.data.SessionNotes.fromFile('SUBJ_ID_001_Notes_260810T140102.notes');
```

---

⬅️ [[Online Analysis|Online-Analysis]] · ➡️ [[Offline Analysis Classes|Offline-Analysis-Classes]] · Full field-level format specs: [[Data Model and File Formats]] (developer track).
