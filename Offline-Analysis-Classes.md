# 🧮 Offline Analysis Classes

> **Track:** 🧑‍🔬 End user · The `mabr.analysis` package: saved `.abr` files in, thresholds out, one session at a time. It is the object-oriented counterpart of the `abr_analysis/` functions on [[Analyzing Your Data]], and the place new offline work is meant to go.

`+mabr/+analysis/` does the same job as the `abr_analysis/` pipeline, reads the same `.abr` files, and reproduces its results. The difference is in how it is organized: each step does one thing, and batching is a loop **you** write rather than one built into the functions. The function pipeline is unchanged and still works.

**No extra toolboxes.** Nothing here needs the Statistics, Curve Fitting, or Parallel Computing toolboxes, and nothing needs a File Exchange download (`parfor_progress`, `colorcet`, …). It runs anywhere MABR runs, including an analysis machine with no audio hardware, and it never opens the acquisition app.

## 🚀 One session, start to finish

A **session** is one folder of `.abr` files: one animal, one sitting. Five methods take it from filenames to thresholds:

```matlab
s = mabr.analysis.Session("C:\data\abr_data\SUBJ-ID-1107\ABR_001");  % parse() runs here

s.segment();                 % filter each whole trace, cut it into sweeps
s.reject();                  % flag artifact sweeps
s.detect();                  % permutation-test each condition
s.estimateThresholds();      % fit one threshold per frequency

s                            % a summary: files, conditions, sweeps, thresholds
s.Thresholds                 % the answer, as a table
s.plotGrid();                % Level × Frequency grid of averages, threshold marked
s.plotAudiogram();           % thresholds against frequency, with CIs
```

| Step | Method | What it does |
| --- | --- | --- |
| 1 | `parse()` | Reads every file's metadata into `s.Files`, one row per file. Runs when the Session is built |
| 2 | `segment()` | Filters each **whole** continuous trace, then windows it into sweeps grouped into `s.Conditions`, one row per stimulus combination |
| 3 | `reject()` | Flags artifact sweeps. Flags only; nothing is deleted |
| 4 | `detect()` | Asks, for each condition, whether the sweeps contain a time-locked response |
| 5 | `estimateThresholds()` | Fits a threshold along the level axis, per frequency (or per whatever else varies) |

Options go on the constructor (name-value):

| Option | Default | Meaning |
| --- | --- | --- |
| `Window` | `[-12 12]` ms | The sweep window cut around each onset. Include pre-stimulus baseline |
| `ResponseWindow` | `[0 10]` ms | The part of each sweep that artifact features and detection look at |
| `Filter` | 300–3000 Hz band | A `mabr.analysis.Filter` (below) |
| `FilePattern` | `"\.abr$"` | Regular expression a filename must match |
| `KeepTraces` | `true` | Keep each file's continuous trace in memory, so re-segmenting costs no disk reads. Switch off for a session too large to hold |
| `Verbose` | `true` | Print progress to the command window |

> ⚠️ **Test Mode files are called out.** If any file in the folder was recorded in [[Test Mode|Test-Mode]], `parse()` prints a warning, `s.TestMode` is `true`, and the summary says `[TEST MODE]`. Those samples are the stimulus, not a subject.

## 🏭 A whole study

A study is your own loop over sessions. `Session.find` lists every folder under a root that holds `.abr` files:

```matlab
paths   = mabr.analysis.Session.find("C:\data\abr_data");
results = "C:\data\abr_data\analysis";
ALL     = table();

for k = 1:numel(paths)
    try
        s = mabr.analysis.Session(paths(k), Window=[-12 12], ResponseWindow=[0 10]);
        s.segment();
        s.reject(Method="median", Feature="absPeak");
        s.detect(Method="tfce", NumPermutations=1000, Seed=1);
        s.estimateThresholds(Type="glm", FitTarget="binary", Criterion=0.5);
        s.saveResults(fullfile(results, s.Name + ".mat"));

        T = removevars(s.Thresholds, "Fit");
        T.Session = repmat(s.Name, height(T), 1);
        T.Subject = repmat(s.Subject, height(T), 1);
        ALL = [ALL; T];                                   %#ok<AGROW>
    catch ME
        warning('%s failed: %s', paths(k), ME.message);
    end
end
writetable(ALL, fullfile(results, "thresholds.csv"));
```

This is a trimmed version of **`examples/quick_analysis.m`** in the repository. Edit its CONFIG block (data root, results folder, whether to plot, permutation count) and run it. It keeps every Session in `SESSIONS` with its traces cached, so trying another setting afterwards costs no disk reads.

## 📋 Conditions are a table

`s.Conditions` has one row per stimulus condition and one column per stimulus parameter:

```text
    Frequency    Level    nSweeps    nRejected    Sweeps           p       isSig
    _________    _____    _______    _________    ___________    ______    _____
        8         30        512         14        {481x512}      0.0010    true
        8         60        512          9        {481x512}      0.0010    true
       16         30        512         21        {481x512}      0.4230    false
```

The parameter columns come from each file's `SIG.informativeParams`, so a bank that varies three things produces three columns and nothing has to be told which two to use. **Files that share a condition are concatenated**, so a topped-up or repeated measurement adds sweeps. (The older `extractABRResponses` silently kept only the last file.)

Getting at the data:

```matlab
X  = s.sweeps(3);                               % [nSamples x nSweeps], rejected ones excluded
Xa = s.sweeps(3, IncludeRejected=true);         % ...or every sweep
Xp = s.sweeps(3, Polarity="positive");          % one polarity (from ADC.SweepPolarity)
M  = s.means();                                 % [nSamples x nConditions]; NaN where nothing survived
t  = s.Time;                                    % ms, one entry per sample

[S,U,levels,freqs] = s.grid("Level","Frequency");   % the [level x frequency] cell array
                                                    % the older functions use
```

`grid` also takes `Reduce="mean"` (means instead of sweep matrices), `Where=` (restrict to some parameter values), and `Window=` (crop to a time range).

## 🎚️ Filtering happens before segmentation

`mabr.analysis.Filter` is the offline band: an equiripple FIR high pass (150 Hz stop / 300 Hz pass) and low pass (3000 Hz pass / 4200 Hz stop), run with `filtfilt` so that no peak latency moves. `segment()` applies it to each **whole continuous trace** before cutting sweeps out of it, because a sweep is only a few hundred samples and the filter's edge transient would land on the response.

```matlab
s.Filter = mabr.analysis.Filter(HighPass=[100 200], LowPass=[2000 3000]);   % [stop pass], [pass stop]
s.segment();                        % re-cut with the new band; no disk reads (KeepTraces)

s.Filter = mabr.analysis.Filter(HighPass=[]);      % low pass only
s.Filter = mabr.analysis.Filter(HighPass=[], LowPass=[]);   % unfiltered: a legitimate reprocessing choice

s.Filter = mabr.analysis.Filter.fromObject(HdHP, HdLP);      % fdesign / dsp.FIRFilter objects made elsewhere
s.Filter = mabr.analysis.Filter.fromCoefficients(bHP, bLP);  % or plain coefficients
```

Re-segmenting resets the rejection flags, so run `reject()` (and `detect()`) again after it.

## 🚫 Rejected sweeps are flagged, never deleted

`reject()` writes a logical flag per sweep and nothing else. `sweeps()`, `means()`, and every plot exclude flagged sweeps by default, and `IncludeRejected=true` gets them back. So changing your mind about a rejection setting never means reloading. `clearRejected()` removes every flag.

**The rig's own verdict comes in with the data.** `.abr` files carry `ADC.IsArtifact`, and `segment()` starts from those flags. Pass `HonorAcquisitionArtifacts=false` to start clean instead.

There are two families of criterion, and they answer different questions:

```matlab
s.reject(Method="median", Feature="absPeak");       % RELATIVE: an outlier among its neighbours
s.reject(Method="threshold", Threshold=100e-6);     % ABSOLUTE: over 100 µV, full stop
s.reject(Method="median", Plot=true);               % ...and show a diagnostic per condition
```

- **Relative** (`median`, `mean`, `quartiles`, `grubbs`, `gesd`, `movmedian`, `movmean`) uses `isoutlier` within each condition. It adapts to each electrode and animal, but it always finds *something*, even in clean data, and it can never condemn a condition that is uniformly bad.
- **Absolute** (`threshold`) is what the live rig does. It is comparable across a session, and it *can* condemn a whole condition, which is sometimes the truth.

Features: `rms`, `std`, `meanabs`, `peak2peak`, `posPeak`, `negPeak`, `absPeak`, computed inside the response window. By default new flags are added to the existing ones (`Keep=true`).

## 🔬 Detection

`detect()` runs a **sign-flip permutation test** on each condition: are these sweeps time-locked to anything, or are they noise? The null distribution comes from flipping the sign of whole sweeps at random. Every statistic is two-sided and corrected over samples, so the p-value needs no further correction for the length of the window.

| Method | Statistic | Character |
| --- | --- | --- |
| `tfce` (default) | Threshold-free cluster enhancement | No cluster threshold to choose; usually the most sensitive on ABR data |
| `clusterMass` | Largest summed-t run above the t threshold | Sensitive to sustained deflections |
| `tmax` | Largest \|t\| anywhere | Strictest; the only one with no free parameter |

```matlab
s.detect(Method="tfce", NumPermutations=2000, Seed=1);
```

Each condition gains `p`, `isSig`, and `strength` (the observed statistic: graded evidence, not just yes/no). Other options: `Alpha` (0.05), `MinClusterSize`, `Window` (defaults to the response window), and `UseParallel=true` to spread the conditions over a `parfor`. That is the one opt-in use of the Parallel Computing Toolbox; the default runs without it.

> ⚠️ **Always seed it.** A threshold is fitted to these p-values, so an unseeded test makes the threshold itself change between re-analyses of the same data. The default seed is 1.

## 📐 Thresholds, and what `Criterion` means

```matlab
s.estimateThresholds(Type="glm", FitTarget="binary", Criterion=0.5);
```

`estimateThresholds` fits one threshold per group along the level axis. The level and frequency parameters are recognized by name (`Level`, `SoundLevel`, `Intensity`, … / `Frequency`, `Freq`, `CF`, …), and it groups by every varying parameter except the level. Pass `LevelParam=` or `GroupBy=` to override.

Four models, differing in what they assume:

| `Type` | Model | Assumes |
| --- | --- | --- |
| `glm` (default) | Binomial logistic regression on the yes/no detections | The psychometric reading: the probability of detection rises with level |
| `sigmoid` | Logistic growth curve on the graded detection **strength** | Strength grows sigmoidally. Uses more of the evidence than a yes/no collapse |
| `isotonic` | Monotone fit | Only that detection does not get worse with level. The safe choice for a short or noisy series |
| `minimum` | The lowest level detected | Nothing. Entirely determined by your level spacing, so it is a fallback, not a default |

### ⚠️ `Criterion` means two different things, and `FitTarget` decides which

This is the easiest thing here to misread and misreport.

- On **binary** detections (`FitTarget="binary"`), `Criterion` is a **probability**. `Criterion=0.5` is the level at which a response is detected half the time. That is what "ABR threshold" normally means.
- On graded **strength** (`FitTarget="strength"`), `Criterion` is a **fraction of the response range**. `Criterion=0.5` is the **half-maximum of the growth function**, which is a materially *higher* level, because the response keeps growing after it first appears.

Left on `FitTarget="auto"`, each model gets the target it models: `glm` uses binary, while `sigmoid` and `isotonic` use strength. So **ask for `FitTarget="binary"` explicitly** when you want a detection threshold from a sigmoid or isotonic fit. (`FitTarget="p"` fits the complement of the p-value.)

The sigmoid's upper and lower limits are **pinned to the observed range**, and only its midpoint and slope are fitted. Four free parameters on six or eight levels is too many whenever the response is still growing at the loudest level, which is the usual case: the fit then invents a ceiling far above anything measured and moves the threshold out with it. (To fit all four, call `mabr.analysis.Threshold.estimate` yourself with `Asymptotes="fit"`.)

### `Inf` means "no response"

A threshold that was never reached is **`Inf`**, never a made-up number. It means no response at any level presented, which is a finding. What to *plot* for it is your decision; `plotAudiogram` draws it as an open marker at the top of the axis with an upward arrow, and `Inf` will not quietly enter an average as a number.

### The Thresholds table

| Column | Meaning |
| --- | --- |
| *(group columns)* | e.g. `Frequency` |
| `Threshold`, `CILower`, `CIUpper` | The fit and its confidence interval (Monte Carlo, `CIAlpha` = 0.05) |
| `Curated`, `IsCurated` | The human answer (starts equal to the fit) and whether a human set it |
| `Type`, `FitTarget`, `LevelParam` | What was actually fitted, and to what |
| `NumLevels`, `NumSig` | Levels in the series, and how many were detected |
| `Fit` | The full fit, for `mabr.analysis.Plot.detection` |

Other options: `Extrapolate` (allow a threshold beyond the levels tested, default true), `NearestLevel` (snap to a tested level, default false), `Seed`.

## ✍️ Curation keeps both answers

```matlab
row = s.thresholdRow("Frequency", 16);
s.setThreshold(row, 45);        % your value goes in Curated; the fit stays in Threshold
s.setThreshold(row, Inf);       % "no response"
s.plotAudiogram();              % plots Curated by default; Curated=false for the fit
```

The fit and the human answer are kept side by side because a disagreement between them is information, and because a curated session should still be able to say what the model said.

**`examples/curate_thresholds.m`** walks a saved results file row by row. For each threshold it draws the fitted series (`Plot.detection`) beside that frequency's level stack (`plotStack`), prints the fit and its CI, and asks for a value: **Enter** to leave it, a number to curate, **i** for `Inf`, **q** to stop. It then shows the audiogram and saves to a *new* file (`<name>_curated.mat`), so the fit-only results are never overwritten.

## 🖼️ Plots

The Session methods are thin wrappers:

```matlab
s.plotGrid();                         % Level × Frequency; Normalize="column", Window=[-2 10]
s.plotGrid(Thresholds=false, Palette="fire");
s.plotAudiogram(CI=false);
s.plotStack(16);                      % the 16 kHz level series as a waterfall
```

Every figure is really a static method of `mabr.analysis.Plot` taking **plain data**, so it can be drawn from a results file long after the object that made it is gone, or from numbers that never came from a Session at all:

```matlab
[S,~,levels,freqs] = s.grid("Level","Frequency",Reduce="mean");
mabr.analysis.Plot.grid(S, s.Time, levels, freqs, Threshold=s.Thresholds.Curated.');
mabr.analysis.Plot.audiogram(freqs, thresh, CI=[lo; hi]);
mabr.analysis.Plot.stack(S(:,1), s.Time, levels);     % one frequency
mabr.analysis.Plot.detection(s.Thresholds.Fit{1});    % the evidence behind one threshold
mabr.analysis.Plot.waveform(s.sweeps(3), s.Time, Band="ci", Sweeps=true);
```

`mabr.analysis.Plot.palette(n,name)` provides perceptually uniform colormaps of its own (`linear`, `fire`, `rainbow`, `blue`, `gray`), so a figure looks the same without `colorcet` installed.

## 💾 Saving and reloading

```matlab
s.saveResults("results/SUBJ-ID-1107_ABR_001.mat");
s.saveResults("results/small.mat", IncludeSweeps=false);   % much smaller; still every answer

s2 = mabr.analysis.Session.fromResults("results/SUBJ-ID-1107_ABR_001.mat");
s2.plotAudiogram();
```

The file is a **plain struct** of tables and arrays, deliberately not the object, so it keeps opening when the class changes: `load` it and you have `Files`, `Conditions`, `Thresholds`, `Time`, the windows, the sample rate, a description of the filter, and the Test Mode flag. `fromResults` rebuilds a Session from it for plotting and curation. A reloaded session has no cached traces, so re-segmenting needs the original folder.

## 🧩 Using the pieces on their own

Everything a step does to **one condition** lives in its own class and needs no Session:

| Class | Does | Unit it works on |
| --- | --- | --- |
| [[mabr.analysis.Session\|mabr.analysis.Session-Class-Reference]] | Orchestration for one session | a folder |
| [[mabr.analysis.Filter\|mabr.analysis.Filter-Class-Reference]] | The zero-phase FIR band | one trace |
| [[mabr.analysis.Artifacts\|mabr.analysis.Artifacts-Class-Reference]] | Per-sweep artifact flags | one condition |
| [[mabr.analysis.PermTest\|mabr.analysis.PermTest-Class-Reference]] | Sign-flip permutation test | one condition |
| [[mabr.analysis.Threshold\|mabr.analysis.Threshold-Class-Reference]] | Detection, and threshold fitting | one condition / one series |
| [[mabr.analysis.Plot\|mabr.analysis.Plot-Class-Reference]] | Every figure | plain data |
| [[mabr.analysis.Progress\|mabr.analysis.Progress-Class-Reference]] | A console progress counter (replaces `parfor_progress`) | — |

Every matrix is `[nSamples x nSweeps]`, one column per sweep. (The old `permtest` took the transpose.)

```matlab
X = s.sweeps(3);                                         % or any matrix from anywhere

f = mabr.analysis.Filter;                                % the default band
f = f.design(12000);                                     % design once per sample rate
y = f.apply(trace);                                      % whole continuous trace

isArt = mabr.analysis.Artifacts.detect(X, Method="threshold", Threshold=50e-6);

[p,res] = mabr.analysis.PermTest.run(X(:,~isArt), Method="tfce", Seed=1);
mabr.analysis.PermTest.plot(res);

d   = mabr.analysis.Threshold.detect(X, Method="tfce", Seed=1);        % one condition
fit = mabr.analysis.Threshold.fit(levels, isSig, Type="glm");          % one series
fit.Threshold                                                          % Inf if never reached
```

## ✅ How it is tested

`tests/verify_analysis.m` builds a synthetic session on disk (real `.abr` files with a response that appears above a known level) and runs the whole pipeline over it. It checks the recovered waveform against the one written, the flagged sweeps against the ones corrupted, the vectorized permutation statistics against a naive implementation, both readings of `Criterion` separately, and the recovered thresholds against the level the response was built to appear at. It needs no hardware, and it runs in the suite and in **Help ▸ Verification Tests…** ([[Verification Suite]]).

## Differences from `abr_analysis/`

| | `abr_analysis/` | `mabr.analysis` |
| --- | --- | --- |
| Conditions | N-D cell array `S{level,freq}` + `U` | A table; any number of parameters (`grid()` gives the old form) |
| Files sharing a condition | The last one overwrites | Concatenated |
| Artifacts | Removed | Flagged; the rig's `ADC.IsArtifact` read in |
| Polarity | Not read | `ADC.SweepPolarity` read; `sweeps(...,Polarity=)` |
| Test Mode files | Not noticed | Called out |
| Dependencies | `parfor_progress`, plus Statistics / Curve Fitting for the `glm` / `sigmoid` thresholds | None beyond MABR's own |
| Permutations | One at a time | Vectorized in blocks |

---

⬅️ [[Analyzing Your Data]] · Developer track: [[Data Model and File Formats]]
