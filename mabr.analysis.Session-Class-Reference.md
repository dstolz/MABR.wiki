# `mabr.analysis.Session` Class Reference

One ABR session (one folder of `.abr` files: one animal, one sitting), taken offline from
filenames to thresholds:
[+mabr/+analysis/Session.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/Session.m).

This page covers the class member by member. Read [[Offline Analysis Classes]] first for how
the seven classes in `+mabr/+analysis` divide up the work.

## Table of contents

- [Class diagram](#class-diagram)
- [One session, and batching is your loop](#one-session-and-batching-is-your-loop)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [The three tables](#the-three-tables)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member and `#` a private one. Properties set by the pipeline steps are
`SetAccess = protected`, so you can read them but not assign them.

```mermaid
classDiagram
    class Session {
        <<handle>>
        +Path
        +Name
        +Subject
        +Date
        +Files
        +Conditions
        +Thresholds
        +SampleRate
        +Window = [-12 12]
        +Time
        +ParamNames
        +TestMode
        +Filter
        +ResponseWindow = [0 10]
        +FilePattern
        +KeepTraces = true
        +Verbose = true
        +NumFiles
        +NumConditions
        +ResponseRows
        +Reserved$
        +LevelAliases$
        +FrequencyAliases$
        +Version$ = 1
        #Traces
        #Onsets
        +Session(sessionPath, opts)
        +parse()
        +segment(opts)
        +reject(opts)
        +clearRejected()
        +detect(opts)
        +estimateThresholds(opts)
        +setThreshold(row, value)
        +thresholdRow(param, value)
        +sweeps(row, opts)
        +means(opts)
        +grid(rowParam, colParam, opts)
        +timeVector(window)
        +varyingParams()
        +levelParam()
        +frequencyParam()
        +plotGrid(opts)
        +plotAudiogram(opts)
        +plotStack(colValue, opts)
        +saveResults(ffn, opts)
        +toStruct(includeSweeps, includeFits)
        +describe()
        +disp()
        +find(rootPath, opts)$
        +fromResults(ffn)$
        +subjectFrom(pth)$
        #detectOne(X, args)$
        #readRecord(a, dirEntry)$
        #rowsToTable(rows)$
        #traceFor(i)
        #sweepCell()
    }

    Session *-- Filter : Filter, applied to each whole trace
    Session ..> Artifacts : reject(), windowMask
    Session ..> Threshold : detect() and estimateThresholds()
    Threshold ..> PermTest : run()
    Session ..> Plot : plotGrid / plotAudiogram / plotStack
    Session ..> Progress : one per loop
    Session ..> io : quietDeviceWarnings
```

The five steps, and the table each one writes:

```mermaid
flowchart LR
    D[".abr folder"] -->|"parse()"| F["Files<br/>one row per file"]
    F -->|"segment()"| C["Conditions<br/>one row per condition"]
    C -->|"reject()"| C2["+ Rejected flags"]
    C2 -->|"detect()"| C3["+ p / isSig / strength"]
    C3 -->|"estimateThresholds()"| T["Thresholds<br/>one row per series"]
```

## One session, and batching is your loop

A Session only has to be right about **one** folder. It never loops over sessions,
subjects or studies. A study is a `for` loop you write over `Session.find(root)`. This
means a failure in one session is yours to catch. It also means that nothing inside the
class guesses how a study is organized.

Session itself does little arithmetic. Each step hands the per-condition work to a class
you can also call with no Session involved:

| Step | Delegates to | Unit |
|---|---|---|
| `segment` | [[mabr.analysis.Filter\|mabr.analysis.Filter-Class-Reference]] | one trace |
| `reject` | [[mabr.analysis.Artifacts\|mabr.analysis.Artifacts-Class-Reference]] | one condition |
| `detect` | [[mabr.analysis.Threshold\|mabr.analysis.Threshold-Class-Reference]] → [[mabr.analysis.PermTest\|mabr.analysis.PermTest-Class-Reference]] | one condition |
| `estimateThresholds` | `mabr.analysis.Threshold.estimate` | one level series |
| `plot*` | [[mabr.analysis.Plot\|mabr.analysis.Plot-Class-Reference]] | plain data |

Three rules shape the rest of the class:

- **Conditions are a table, not an N-D cell array.** There is one row per condition and
  one column per stimulus parameter. The columns are named from each file's
  `SIG.informativeParams`, so a bank that varies three things works without anyone
  hard-coding which two they were. `grid()` reshapes the table into the older
  `S{level,freq}` + `U` form for code that still needs it.
- **Rejection flags sweeps and never deletes them.** This is the same rule as
  `mabr.data.Recording.IsArtifact`. `sweeps()` and every average skip flagged sweeps by
  default. Because nothing is deleted, you can change a rejection setting without
  reloading.
- **Filtering runs on the whole continuous trace before segmentation.** A sweep is only a
  few hundred samples, so the filter's edge transient would land on the response. The
  continuous trace has an edge only at its two ends.

## Properties

### `SetAccess = protected`, written by the steps

| Property | Default | Meaning |
|---|---|---|
| `Path` | `""` | Folder the session was read from |
| `Name` | `""` | Folder name |
| `Subject` | `""` | `SUBJ_ID_###`-style token taken from the path (`subjectFrom`), or else from a `subject` column in `Files` |
| `Date` | `NaT` | Earliest file timestamp |
| `Files` | `table()` | One row per `.abr` file. See [the three tables](#the-three-tables) |
| `Conditions` | `table()` | One row per unique stimulus combination |
| `Thresholds` | `table()` | One row per threshold series |
| `SampleRate` | `NaN` | ADC rate of the loaded files. If files disagree, the first rate is used and a warning is printed |
| `Window` | `[-12 12]` ms | Segmentation window around each onset |
| `Time` | `[]` | ms, one entry per sweep sample, set by `segment` |
| `ParamNames` | `string.empty` | Stimulus parameters found: every `Files` column before `timestamp` |
| `TestMode` | `false` | `true` if **any** file was recorded in Test Mode |

### Public

| Property | Default | Meaning |
|---|---|---|
| `Filter` | `mabr.analysis.Filter` | Applied to each whole trace before segmentation. It is redesigned automatically when its rate does not match `SampleRate` |
| `ResponseWindow` | `[0 10]` ms | Window used by the artifact features and by detection |
| `FilePattern` | `"\.abr$"` | Regular expression a file **name** must match. `parse` lists `*.abr` first and then filters by this pattern |
| `KeepTraces` | `true` | Keep each file's continuous trace in memory so re-segmenting costs no disk reads. Turn it off for a session too large to hold |
| `Verbose` | `true` | Print progress (`mabr.analysis.Progress`) and one-line notes |

### Dependent

| Property | Value |
|---|---|
| `NumFiles` | `height(Files)` |
| `NumConditions` | `height(Conditions)` |
| `ResponseRows` | Logical mask into `Time` selecting `ResponseWindow` |

### Constant

| Property | Value |
|---|---|
| `Reserved` | `["Sweeps","Rejected","Polarity","SweepFile","nSweeps","nRejected","nFiles","p","isSig","strength","Detection"]`. These column names are reserved in `Conditions`, so a stimulus parameter with one of these names would collide |
| `LevelAliases` | `["Level","SoundLevel","Intensity","dB","Attenuation"]`. Case is ignored |
| `FrequencyAliases` | `["Frequency","Freq","CF","Carrier"]`. Case is ignored |
| `Version` | `1`. The results-file format |

### Private

`Traces` and `Onsets` are cell arrays with one entry per file: the cached trace (kept in
its stored precision) and a struct of `.idx` (onsets), `.art` (the rig's `IsArtifact`) and
`.pol` (`SweepPolarity`).

## Methods

### The five steps

Each step stores its result on the object **and** returns it.

| Method | What it does |
|---|---|
| `Session(sessionPath, Name=Value)` | Options are `FilePattern`, `Filter`, `Window`, `ResponseWindow`, `KeepTraces`, `Verbose`, and `Parse` (default `true`, which calls `parse()`). `Session("")` or `Session()` builds an empty, unparsed Session |
| `T = parse()` | Reads every matching file's `ABR_Data` into `Files`. Unreadable or malformed files are skipped with a warning. Device warnings from legacy files are silenced for the duration (`mabr.data.io.quietDeviceWarnings`) |
| `T = segment(Name=Value)` | Filters each whole trace, then windows it into sweeps grouped into `Conditions`. Options: `Window` and `Filter` (each overrides and **updates** the property), `HonorAcquisitionArtifacts` (default `true`), `Detrend` (polynomial order, default `NaN` = none) |
| `T = reject(Name=Value)` | Calls `Artifacts.detect` on each condition separately. Options: `Feature` (`"absPeak"`), `Method` (`"median"`), `Threshold` (`Inf`), `MethodArgs` (`struct()`), `Window` (default `ResponseWindow`), `Keep` (default `true`: OR the new flags into the existing ones), `Plot` (default `false`) |
| `clearRejected()` | Drops every flag, **including the rig's own** |
| `T = detect(Name=Value)` | Runs a permutation test on every condition and adds `p`, `isSig`, `strength` and `Detection`. Options: `Method` (`"tfce"`), `NumPermutations` (`1000`), `Alpha` (`0.05`), `MinClusterSize` (`1`), `Window` (default `ResponseWindow`), `Seed` (`1`), `UseParallel` (`false`, uses a `parfor` over conditions) |
| `T = estimateThresholds(Name=Value)` | Fits one threshold per group along the level axis. Options: `LevelParam` (`""` = auto), `GroupBy` (default: every varying parameter except the level), `Type` (`"glm"`), `FitTarget` (`"auto"`), `Criterion` (`0.5`), `Extrapolate` (`true`), `NearestLevel` (`false`), `CIAlpha` (`0.05`), `Seed` (`1`). If `detect()` has not been run yet, this calls it first with its defaults |

`segment` **concatenates** files that share a condition. `extractABRResponses` silently
overwrote them instead, so under `segment` a repeated or topped-up measurement adds sweeps
rather than replacing them. Conditions come out in **parameter order**, not file order,
so a session reads the same way whatever sequence it was run in. Sweeps whose window runs
off either end of the trace are dropped.

`estimateThresholds` weights each level by its **clean** sweep count
(`nSweeps - nRejected`). It does not expose `Asymptotes` or `CINumSamples`. Those take
`Threshold.estimate`'s defaults (`"fixed"`, `2000`). To change them, call
`Threshold.estimate` yourself.

### Curation

| Method | What it does |
|---|---|
| `setThreshold(row, value)` | Writes `value` to `Curated(row)` and sets `IsCurated(row) = true`. The fitted `Threshold` is left untouched. Pass `Inf` for "no response" |
| `row = thresholdRow(param, value)` | Returns the row whose grouping column `param` equals `value`, e.g. `thresholdRow("Frequency",16)`. Returns `[]` when no row matches |

### Access

| Method | What it does |
|---|---|
| `X = sweeps(row, Name=Value)` | Returns one condition's sweeps as `[nSamples x nKept]`. Options: `IncludeRejected` (`false`), `Polarity` (`"all"` / `"positive"` / `"negative"`), `Window` (ms crop) |
| `M = means(Name=Value)` | Returns one mean per condition as `[nSamples x nConditions]`. A condition with no surviving sweeps is a **NaN column, not zeros**, because zeros would draw as a flat trace that looks like a real null. Options: `IncludeRejected`, `Polarity` |
| `[S,U,rowVals,colVals] = grid(rowParam, colParam, Name=Value)` | Reshapes to the legacy `[row x col]` cell array plus the `U` struct of unique values. Parameters default to `levelParam()` / `frequencyParam()`. Options: `IncludeRejected`, `Reduce` (`"none"` / `"mean"`), `Where` (struct of param = values), `Window`. Two conditions that land on one tile are concatenated |
| `t = timeVector(window)` | Returns `Time` restricted to `window` (default `[-Inf Inf]`) |
| `names = varyingParams()` | Parameters that take more than one value in `Conditions` |
| `pn = levelParam()` | The first `ParamNames` entry matching `LevelAliases`, or the single varying parameter. Otherwise throws `noLevelParam` |
| `pn = frequencyParam()` | The first match of `FrequencyAliases`, or the single varying non-level parameter. Otherwise `""` |

### Plotting

These are thin wrappers. The drawing itself is in `mabr.analysis.Plot`.

| Method | What it does |
|---|---|
| `[ax,tl] = plotGrid(Name=Value)` | Level × frequency grid of means (`Plot.grid`). Options: `RowParam`, `ColParam`, `Window` (`[-2 10]`), `Normalize` (`"column"`), `Palette` (`"linear"`), `Thresholds` (`true`), `Curated` (`true`), `Parent`. Threshold rules are drawn only when there is exactly one threshold per column |
| `ax = plotAudiogram(Name=Value)` | Thresholds against frequency (`Plot.audiogram`). Options: `Curated` (`true`), `CI` (`true`), `Parent`, `Hold` (`false`) |
| `ax = plotStack(colValue, Name=Value)` | One frequency's level series as a waterfall (`Plot.stack`). Options: `Window` (`[-2 10]`), `Palette`, `Parent` |

### Persistence and display

| Method | What it does |
|---|---|
| `ffn = saveResults(ffn, Name=Value)` | Saves `toStruct(...)` with `save(ffn,'-struct',...)` and creates folders as needed. Options: `IncludeSweeps` (`true`), `IncludeFits` (`true`) |
| `R = toStruct(includeSweeps, includeFits)` | A **plain struct** with fields `Version`, `Path`, `Name`, `Subject`, `Date`, `SampleRate`, `Window`, `ResponseWindow`, `Time`, `ParamNames`, `TestMode`, `Files`, `Conditions`, `Thresholds`, `FilterDescription` |
| `s = describe()` | One-line summary, tagged `[TEST MODE]` where it applies |
| `disp()` | Multi-line console summary. It prints whatever the verbosity setting is, which is why it is one of the deliberate direct `fprintf` users that does not go through the logger |

## Static methods

| Method | What it does |
|---|---|
| `paths = find(rootPath, Pattern="*.abr")` | Every folder under `rootPath` (searched recursively) that holds matching files. Returns a unique `[n x 1] string` |
| `obj = fromResults(ffn)` | Rebuilds a Session from a `saveResults` file. Fields missing from the file keep their class defaults |
| `s = subjectFrom(pth)` | Returns the `SUBJ[_-]?ID[_-]?\d+` token from a path, or `""` |

> ⚠️ **A Session rebuilt by `fromResults` does not get its filter back.** Only
> `FilterDescription` is saved, so `Filter` returns to the class default. The cached traces
> are not saved either. Re-segmenting reads the files again from `Files.folder`, which
> only works if they are still there.

## The three tables

**`Files`**, one row per file: a column for each informative parameter, then
`timestamp`, `fileName`, `folder`, `nSweeps`, `SampleRate`, `TestMode`. If a file lacks a
parameter the others carry, that cell is filled with `NaN`, `""` or `false`, whichever
matches the column type. Parameter values are read from `SIG.<name>` and fall back to the
older `SIG.dataParams.<name>`.

**`Conditions`**, one row per condition: the parameter columns, then

| Column | Added by | Content |
|---|---|---|
| `Sweeps` | `segment` | `{[nSamples x nSweeps]}` filtered sweeps |
| `Rejected` | `segment`, `reject` | `{1 x nSweeps logical}` |
| `Polarity` | `segment` | `{1 x nSweeps}` ±1, taken from `ADC.SweepPolarity` (all `+1` when the file has none) |
| `SweepFile` | `segment` | `{1 x nSweeps}` row index into `Files` |
| `nSweeps` / `nRejected` / `nFiles` | `segment`, `reject` | Counts |
| `p` / `isSig` / `strength` | `detect` | Global p-value, verdict, and max-statistic |
| `Detection` | `detect` | `{struct}` returned by `Threshold.detect` (including the full `PermTest` result) |

**`Thresholds`**, one row per group: the grouping columns, then `Threshold`, `CILower`,
`CIUpper`, `Curated` (seeded from the fit), `IsCurated`, `Type` (the model actually used),
`FitTarget`, `NumLevels`, `NumSig`, `Fit` (the `Threshold.fit` output struct) and
`LevelParam`.

## Defaults that are decisions

- **`HonorAcquisitionArtifacts = true`.** The flags start from the rig's own `ADC.IsArtifact`,
  and `reject(Keep=true)` can only add to them. A second criterion never argues a sweep
  back in.
- **`detect` defaults to `"tfce"` with `Seed = 1`.** The underlying `Threshold.detect` and
  `PermTest.run` default to `"clusterMass"` with the global `rng`. Session pins the seed
  because a threshold is fitted to these p-values, so an unseeded test would make the
  threshold jitter between re-analyses of the same data.
- **`FitTarget = "auto"` gives each model the target it models**: binary detections for
  `glm` and `minimum`, graded strength for `sigmoid` and `isotonic`. On strength, a
  `Criterion` of `0.5` is the **half-maximum of the growth function**, which is a larger
  number than the detection threshold. Pass `FitTarget="binary"` to get a detection
  threshold from a sigmoid or isotonic fit. See
  [[mabr.analysis.Threshold|mabr.analysis.Threshold-Class-Reference]].
- **A threshold that is never reached is `Inf`.** It is never replaced by a made-up
  number, and what to plot for it is the caller's decision.
- **Test Mode is announced, not refused.** `parse` sets `TestMode` and, when `Verbose`,
  warns how many files carry `ABR_Data.TestMode`. `describe` always tags the session.
  Those samples are the stimulus, not a subject.

## Errors

| Identifier | Raised when |
|---|---|
| `mabr:analysis:Session:noFiles` | `segment` is called before any file has been parsed |
| `mabr:analysis:Session:noConditions` | A step that needs `Conditions` is called before `segment` |
| `mabr:analysis:Session:noThresholds` | Curation or `plotAudiogram` is called before `estimateThresholds` |
| `mabr:analysis:Session:noSuchRow` | `setThreshold` is given a row past the end |
| `mabr:analysis:Session:noSuchGroup` | `thresholdRow` is given a column that is not a grouping column |
| `mabr:analysis:Session:noLevelParam` | The level axis cannot be inferred. Pass `LevelParam` |

## Usage

```matlab
s = mabr.analysis.Session("C:\data\abr_data\SUBJ-ID-1107\ABR_001");
s.segment();
s.reject(Method="threshold", Feature="absPeak", Threshold=100e-6);
s.detect(Method="tfce", NumPermutations=2000, Seed=1);
s.estimateThresholds(Type="glm", FitTarget="binary");

row = s.thresholdRow("Frequency",16);
s.setThreshold(row,45);                       % fit stays in Threshold

s.plotGrid();
s.plotAudiogram();
[S,U,levels,freqs] = s.grid("Level","Frequency");

s.saveResults(fullfile(resultPath, s.Name + ".mat"), IncludeSweeps=false);
```

A study:

```matlab
paths = mabr.analysis.Session.find("C:\data\abr_data");
for k = 1:numel(paths)
    s = mabr.analysis.Session(paths(k), Verbose=false);
    s.segment(); s.reject(); s.detect(); s.estimateThresholds();
    s.saveResults(fullfile(resultPath, s.Name + ".mat"));
end
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: the package in prose
- [[mabr.analysis.Filter|mabr.analysis.Filter-Class-Reference]], [[mabr.analysis.Artifacts|mabr.analysis.Artifacts-Class-Reference]], [[mabr.analysis.PermTest|mabr.analysis.PermTest-Class-Reference]], [[mabr.analysis.Threshold|mabr.analysis.Threshold-Class-Reference]], [[mabr.analysis.Plot|mabr.analysis.Plot-Class-Reference]], [[mabr.analysis.Progress|mabr.analysis.Progress-Class-Reference]]
- [[mabr.data.io|mabr.data.io-Class-Reference]]: what writes the `.abr` files read here
- [[Data Model and File Formats]]: the `ABR_Data` fields read here
- [[Analyzing Your Data]]: the `abr_analysis/` function pipeline these classes parallel
- [[Verification Suite]]: `verify_analysis` drives the whole pipeline over a synthetic session
