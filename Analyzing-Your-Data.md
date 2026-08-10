# 🔎 Analyzing Your Data

> **Track:** 🧑‍🔬 End user · What a `.abr` file holds, how to read one yourself, and the batch pipeline for whole-study threshold estimation.

## What you have after a session

One MAT-file per condition (the `.abr` extension is a convention, not a format):

```matlab
a = load('SUBJ_ID_001_Frequency_8kHz_Level_60dB_260810T141812.abr','-mat');
D = a.ABR_Data;
```

| Field | Contents |
| --- | --- |
| `D.ADC.SampleRate` | Hz, post-decimation (12000 by default) |
| `D.ADC.Data` | the **raw** recorded trace (filters never reach the file) |
| `D.ADC.SweepOnsets` | sample indices of each stimulus onset — recovered from the recorded timing pulses, so they are the truth, not the plan |
| `D.ADC.SweepLength` | sweep window length in samples |
| `D.ADC.SweepPolarity` | `+1`/`−1` per sweep (alternating-polarity conditions) |
| `D.ADC.IsArtifact` | logical per sweep — what acquisition flagged, yours to overrule |
| `D.StartTime` | timestamp |
| `D.SIG.*` | stimulus metadata: `informativeParams`, the named parameters (`Frequency`, `Level`, …), `Label`, and provenance (`StimClass`, `Calibrated`, `CalibrationTime`) |

> ⚠️ **Check `D.SIG.Calibrated` before trusting a level.** `false` means the bank behind this file was uncalibrated — levels are relative, not dB SPL. See [[Designing Stimuli]].

### Do-it-yourself averaging

```matlab
Fs = D.ADC.SampleRate;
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

`SweepPolarity` and `IsArtifact` are always written — a fixed-polarity condition is all `+1` and `0` — so analysis code never has to test for their existence.

Reading a file back into the app's own data model (works for legacy files too, and feeds straight into the Trace Organizer):

```matlab
block = mabr.data.io.importLegacy('file.abr');
to = mabr.ui.TraceOrganizer();
to.addBlock(block); to.show();
```

## The batch pipeline (`abr_analysis/`) 🏭

A **separate, function-based** batch pipeline reprocesses saved `.abr` files for whole-study analysis — grid plots and permutation-test thresholds. It is not part of the acquisition app; the coupling between them is the file format and the filename convention, both protected by a test.

The flow:

```
getABRSessions
  → parseABRFiles            regex over filenames
  → extractABRResponses      load, filter, segment into sweeps by stimulus
  → rejectArtifacts          isoutlier across the whole session
  → filterABRData
  → plotABRGrid              frequency × level grid of averages
  → abrPermutationThreshold  statistically-defined threshold (permtest)
      → abrPermutationThresholdCuration
```

It groups files by the parameters named in `SIG.informativeParams` and by the filename pattern:

```
SUBJ_ID_<n>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

— which is exactly what MABR writes, so a session folder is analyzable as-is.

> ### ⚠️ Known bug — call the functions directly
>
> `batchABRAnalysis`, the top-level driver, calls `parseABRFiles`/`extractABRResponses` with **stale positional arguments** and errors. This is known and deliberately left unfixed. Call the pipeline functions **directly with name-value syntax** instead of going through the driver.

Two more notes:

- The pipeline's artifact rejection (`rejectArtifacts`, `isoutlier` over a session) is independent of acquisition's per-sweep flags — different tools for different moments. The flags are in the file if you want them.
- `extractABRResponses` drops sweeps whose window falls outside the trace, so its output columns do not always pair 1:1 with `SweepPolarity`. Segment from `ADC.Data`/`ADC.SweepOnsets` yourself (as above) when the pairing must hold.
- External dependency: `parfor_progress` (MATLAB File Exchange) — needed by this pipeline only, not by the app.

## Stimulation-only runs: the `.stimlog` 📄

A [[Special Modes|stimulation-only]] session records nothing, so it writes no `.abr` — instead each run produces one **`.stimlog`** (same MAT-file convention): every presentation in play order with stimulus index/ID, polarity, onset sample and time, plus the bank parameters and schedule settings. On a rig where another system does the recording, this is what aligns the two records:

```matlab
s = load('run.stimlog','-mat');
T = struct2table(s.MABR_StimLog.Sequence)   % one row per presentation
```

Runs cut short are honest: unreached presentations are flagged `Presented = false` rather than omitted.

---

⬅️ [[Viewing Your Data]] · Full field-level format specs: [[Data Model and File Formats]] (developer track).
