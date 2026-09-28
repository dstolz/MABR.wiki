# 🧩 Extending MABR

> **Track:** 🛠️ Developer · The extension points, in order of how often they are used: supplying stimuli, ordering how they are presented, defining when a run ends, measuring conditions in the online analysis window, building a different front end, driving the engine raw, and adding metrics.

Three of them share one shape — **a pure function over one stereotyped context struct**, validated when it is picked rather than when it runs, with a `context`, a `validate`, a `sampleContext` where it helps, and a copy-me `custom_template`:

| Extension point | Package | Called | Returns | Runs in |
| --- | --- | --- | --- | --- |
| Presentation strategy | `+stim/+strategy` | **once** per `Schedule.build()` | the order: run(s) of stimulus indices | GUI process, before acquisition |
| Advance criterion | `+stim/+advance` | every live tick (~20 Hz) | one logical: stop the run? | GUI process |
| Online metric | `+metrics/+online` | per condition, per refresh (1 s default) | one number | the metrics worker when there is one, else the GUI process |

## 1. Supplying stimuli

The main integration point, and deliberately small: **you supply single calibrated waveforms; MABR decides how they are presented.**

```matlab
stim(1).signal = [...];          % one presentation, calibrated, at the rig's DAC rate
stim(1).ID     = "8kHz_60dB";
stim(1).Frequency = 8;           % kHz → SIG.Frequency, filename, grouping dim
stim(1).Level     = 60;          % dB  → SIG.Level,     filename, grouping dim
stim(1).informativeParams = {'Frequency','Level'};   % declare what varies
stim(1).WindowDuration    = 0.002;                   % carried, NOT a dimension
```

Save the struct array in a `.mat` and **Load bank…** picks it up, or headlessly `mabr.stim.StimulusSet(stim)`. The waveforms must be at the rig's sample rate (`mabr.AudioSettings.SampleRate`, 192 kHz by default) — `StimulusSet` refuses any other. The full field table, validation rules, and the inference `informativeParams` overrides are on [[Stimulus Pipeline]]; `mabr.stim.demoStimuli` is a complete worked example — read it before writing your own. If your source is stimgen, `fromStimgen` already does everything right (including two subtle things a naive bridge would get wrong — regenerate at the DAC rate rather than resample, and pin the variant selector before reading metadata back).

## 2. Ordering presentations yourself 🔀

When none of the five built-in strategies describes the design you want, `Strategy = 'custom'` hands the ordering to a function of yours — a **pure function from a design to an order**:

```matlab
function runs = my_strategy(ctx)   % ctx in, the presentation order out
```

The contract is defined in one place, `mabr.stim.strategy.context`. Your function is called **once, when the plan is built**, and never again during acquisition — so unlike an advance criterion it may be as expensive as it likes, and for the same reason it cannot react to incoming data. (Reacting to data is what an advance criterion — section 3 below — is for; the two compose.)

### What you are given

| `ctx` field | Kind | Meaning |
| --- | --- | --- |
| `numStimuli` | design | entries in the bank |
| `repetitions` | design | `[1 x n]` presentations owed per entry, already normalized (a scalar arrives expanded) |
| `alternatePolarity` | design | `[1 x n]` logical, which entries alternate polarity |
| `IDs` | design | `{1 x n}` each entry's ID |
| `durations` | design | `[1 x n]` seconds, one presentation of each |
| `params` | design | the bank as a table — `.Names`, `.Values [n x nP]`, `.Varying`, `.Units` — from `StimulusSet.paramTable` |
| `sampleRate` | timing | Hz, the DAC rate the plan renders at |
| `isi` / `isiMode` / `isiRange` / `minISI` / `meanISI` | timing | the spacing settings, as `Schedule` holds them |
| `silencePad` | timing | s of silence bracketing each run |
| `maxRunSamples` | timing | `Config.maxInputBufferLength` — one run is one ring-buffer pass |
| `randStream` | — | the schedule's own `RandStream`; **shuffle with this** |

`ctx.params` is what makes a strategy readable: a bank almost never varies along one dimension, and it lets you sort, group and select by those dimensions **by name** instead of parsing IDs. Anything in `Schedule.StrategyParams` arrives in `ctx` under its own field name, exactly as `AdvanceParams` feeds an advance criterion.

### What you return

Whichever shape is least effort; `mabr.stim.strategy.normalize` reads all three:

| Return | Means |
| --- | --- |
| `seq` — a numeric vector | **one** run presenting those stimulus indices, in that order |
| `{seq1,seq2,…}` — a cell of vectors | that many runs, in that order (the operator can stop cleanly between them) |
| `struct('Runs',…,'Polarities',…)` | the same, with polarity placed by you |

Indices are 1-based into the bank. Empty runs are dropped rather than streamed as silence, and returning nothing is a plan with nothing in it — not an error.

**Polarity is assigned for you** unless you ask otherwise: the k-th presentation of an `alternatePolarity` entry gets `+1` for odd k and `−1` for even k, counted *across the whole plan*, so an entry spread over several runs still comes out balanced. This reproduces the built-in strategies' polarity **exactly**.

### Three rules

1. **Shuffle from `ctx.randStream`** — `randperm(ctx.randStream,n)`, not `randperm(n)`. Building a plan must not perturb global `rng`, and it is what makes `Schedule.Seed` reproduce a whole session.
2. **Watch the run length.** One run is one pass of the ring buffer, so roughly `numel(run)*ctx.meanISI*ctx.sampleRate` must stay under `ctx.maxRunSamples` (~5.8 min at 192 kHz). Split into several runs and the ceiling is per run.
3. **Present each entry its `ctx.repetitions` count**, unless you mean not to. Departing is *logged*, not refused — but the usual cause is a cycle that assumed equal counts, not a design.

Structural mistakes are errors rather than warnings (`mabr:stim:strategy:*`), because no design intends them: an index off the end of the bank, a non-integer, a polarity that is not ±1.

### A worked example

`+mabr/+stim/+strategy/custom_template.m` is a copy-me stereotype and a real strategy — **one run per condition, grouped by frequency, loudest first within each group**, which no built-in can express and which is what a threshold series usually wants (a dead electrode or slipped ear plug shows up in the first minute rather than after twenty spent collecting noise near threshold):

```matlab
function runs = descending_levels(ctx)
    level = paramColumn(ctx,'Level');
    freq  = paramColumn(ctx,'Frequency');
    if isempty(level) && isempty(freq)
        order = 1:ctx.numStimuli;                 % nothing to sort by
    else
        if isempty(freq),  freq  = zeros(ctx.numStimuli,1); end
        if isempty(level), level = zeros(ctx.numStimuli,1); end
        [~,order] = sortrows([freq(:) -level(:)]);   % freq up, level down
        order = order(:)';
    end

    runs = {};
    for i = order
        if ctx.repetitions(i) <= 0, continue, end
        runs{end+1} = repmat(i,1,ctx.repetitions(i));   %#ok<AGROW>
    end
end

function v = paramColumn(ctx,name)
    v = [];
    if isempty(ctx.params.Names), return, end
    j = find(strcmpi(ctx.params.Names,name),1);
    if isempty(j), return, end
    v = ctx.params.Values(:,j);
end
```

Note the helper returns `[]` rather than throwing when the bank has no such parameter: **a strategy that errors on a bank missing the field it hoped for is worse than one that degrades to the obvious thing.** Try it without building a bank at all:

```matlab
ctx  = mabr.stim.strategy.sampleContext();   % Frequency x Level, unequal reps, one alternating entry
runs = descending_levels(ctx)
```

or drive it directly:

```matlab
sch             = mabr.stim.Schedule(stimulusSet,cfg);
sch.Strategy    = 'custom';
sch.StrategyFcn = @descending_levels;
sch.Repetitions(:) = 512;
sch.build();
```

A second shape worth knowing — **a reproducible constrained shuffle** (no stimulus twice in a row) that *constructs* the order rather than reshuffling until one happens to satisfy the constraint, since a uniform shuffle of a few thousand presentations essentially never comes out repeat-free:

```matlab
function seq = no_repeats(ctx)
    left = ctx.repetitions;  seq = zeros(1,sum(left));  prev = 0;
    for k = 1:numel(seq)
        avail = find(left > 0);  avail(avail == prev) = [];
        if isempty(avail), avail = find(left > 0); end   % unavoidable repeat
        best   = avail(left(avail) == max(left(avail)));  % most-owed first
        pick   = best(randi(ctx.randStream,numel(best))); % seeded tie-break
        seq(k) = pick;  left(pick) = left(pick) - 1;  prev = pick;
    end
end
```

### From the GUI

The Presentation panel's **Strategy** dropdown has a **Custom function…** item: pick it, choose your `.m` file, and MABR puts its folder on the path and checks it with `mabr.stim.strategy.validate` — on `sampleContext`'s representative design, unequal repetition counts included — before accepting it. Once accepted the dropdown reads `Custom: <name>`, and the choice is remembered **by file** in a saved configuration; a file that has moved leaves the built-in in place and says so. Two consequences:

- **Early stop follows the plan, not the name.** `Schedule.isIntermixed` asks the built plan whether any run holds more than one stimulus, so a custom strategy emitting one stimulus per run keeps the correlation early-stop and the Repeat button; one that mixes loses them, exactly as the built-in intermixed strategies do.
- **The record names your function.** A `.stimlog`'s `Presentation.Strategy` reads `custom: descending_levels`, not just `custom`.

`Strategy = 'custom'` with no `StrategyFcn` is refused (`mabr:stim:Schedule:noStrategyFcn`) rather than quietly falling back — a session presented in an order nobody chose is worse than one that will not start.

## 3. Defining when a run ends 🎯

An advance criterion is a **pure predicate over a context struct**:

```matlab
function done = my_criterion(ctx)    % one struct in, one logical out
```

`mabr.stim.advance.context` builds `ctx` each ~20 Hz tick by merging your tuning parameters (`AdvanceParams`) with live metrics — which come from the DSP worker's published statistics when there is one, and from the controller's own pipeline otherwise; the criterion itself always runs in the GUI process:

| `ctx` field | Kind | Meaning |
| --- | --- | --- |
| `numSweeps` | metric | **clean** sweeps so far (artifact-flagged excluded) — the count the average is built from |
| `numTotal` / `numArtifacts` | metric | all sweeps · rejected sweeps |
| `corr` | metric | running onset-contrast correlation, 0–1 (`partition_corr`) |
| `elapsedSeconds` | metric | wall-clock since streaming began |
| `targetSweeps` | param | the scheduled repetition count — the hard ceiling |
| `corrThreshold` / `minSweeps` / `maxSweeps` | param | the GUI threshold · floor before firing · optional cap |

Any extra field you put in `AdvanceParams` arrives in `ctx` too. Return `true` → the controller sends `Stop` and the worker halts **within one frame**.

A worked example — correlation with a wall-clock budget:

```matlab
function done = corr_or_timeout(ctx)
    hitCorr    = ctx.numSweeps >= ctx.minSweeps && ctx.corr >= ctx.corrThreshold;
    ranTooLong = ctx.elapsedSeconds >= ctx.maxSeconds;    % your own knob
    done = hitCorr || ranTooLong || ctx.numSweeps >= ctx.maxSweeps;
end
```

```matlab
c.AdvanceFcn    = @corr_or_timeout;
c.AdvanceParams = struct('maxSeconds',120,'maxSweeps',2048, ...
                         'targetSweeps',2048,'corrThreshold',0.5,'minSweeps',64);
```

Rules: **always include a hard cap** (a criterion that never fires runs to the scheduled repetitions); **keep it cheap and side-effect-free** (20 Hz, GUI thread — if you need a metric the pipeline doesn't compute, add it to `mabr.compute.Pipeline` from a `+metrics` function, don't recompute in the predicate). Criteria run **only for runs that hold one stimulus** — an intermixed run pools conditions, so a correlation over it is meaningless and stopping it early unbalances the design; the controller skips the criterion and the GUI greys the control.

**From the GUI:** the Advance dropdown's **Custom…** item browses to your `.m` file, puts its folder on the path, and validates it against the contract (`mabr.stim.advance.validate`) before accepting — a malformed function is refused at selection, not 20 times a second mid-run. Start from `+mabr/+stim/+advance/custom_template.m`.

## 4. A metric for the online analysis window 📈

The [[Online Analysis]] window plots **one number per stimulus condition** against the stimulus parameters. Its metrics are a separate, narrower contract in `+metrics/+online`: one struct in, one number out.

```matlab
function v = my_metric(ctx)
v = max(abs(ctx.Mean))/rms(ctx.Baseline(:));   % peak, in units of baseline noise
end
```

`ctx` is built by `mabr.metrics.online.context`, the authoritative field list:

| `ctx` field | Meaning |
| --- | --- |
| `Sweeps` / `Mean` | `[nSamples x nSweeps]` artifact-clean sweeps and their mean, **windowed** to the analysis window, in volts, filtered by the chain in force |
| `Time` | `[nSamples x 1]` **milliseconds** re onset (a latency is quoted in ms everywhere else in MABR) |
| `SampleRate` | Hz (the ADC rate) |
| `AllSweeps` / `AllTime` | the same, unwindowed |
| `Baseline` | the pre-onset samples — present for a live condition, **empty** once a run is finalized (a finalized `Recording` starts at the onset) |
| `NumSweeps` / `NumTotal` / `NumArtifacts` / `ArtifactRate` | clean sweeps, all sweeps, rejected sweeps, percent rejected |
| `Label` / `ID` / `Params` | what the condition is called, and its informative parameters (`ctx.Params.Level`) |
| `Live` / `Window` | true while the run producing it is still streaming · the `[t0 t1]` ms window as requested |

Return **one** number, in whatever unit you want the axis to read. `NaN` means "not enough data yet" and is drawn as a gap. Guard what you divide by — `Baseline` is empty for a finalized condition, so the example above returns `Inf`/`NaN` there; a real metric should fall back to something that exists in both cases.

Develop it at the command line, with no acquisition:

```matlab
ctx = mabr.metrics.online.sampleContext;
v   = my_metric(ctx)
```

Then pick it from the window's metric dropdown, **Custom function…**. It is run through `mabr.metrics.online.validate` at selection time, so a malformed one is refused with a reason instead of throwing on every refresh; copy `+mabr/+metrics/+online/custom_template.m` to start.

**Where it runs.** With the compute workers on, a custom metric's handle is sent to the **metrics worker** (`Cmd.SetCustomMetric`) and evaluated there, time-boxed between conditions (`mabr.compute.evaluateJobs`). That process exists for exactly this: a metric that *hangs* costs the analysis windows and nothing else. The watchdog cancels and relaunches the worker once, drops every custom metric (there is no telling which one hung), and flags their windows — which then evaluate **nothing** in-process until another metric is picked, because a hang in the GUI is the outcome the worker exists to prevent. A metric that merely *throws* costs its own point and is reported. Without the workers it runs on the GUI thread at the window's refresh interval, so keep it sane. See [[Compute Workers]].

To add a metric to the shipped list instead (`rms`, `p2p`, `peak`, `latency`, `corr`, `splithalf`, `snr`, `noise`, `area`, `sweeps`, `artifacts`), add an `entry(...)` line and a local function to `+metrics/+online/catalog.m` — and delegate the arithmetic to the pure functions in `+metrics` rather than reimplementing it, so the window and a saved `Block` cannot disagree.

## 5. Building a different front end 🖼️

`AcqController` is the whole program; `App` is one view of it. Drive the controller, listen to its events:

```matlab
cfg = mabr.Config;                            % or mabr.Config(fs) for another DAC rate
mabr.pool(1);                                 % size the pool first (3 with compute workers)
c   = mabr.ui.AcqController(cfg,true);        % true = Test Mode (loopback)
% mabr.ui.AcqController(cfg,testing,progressFcn,stimOnly,useCompute)
c.waitUntilReady(120);                        % one-time worker handshake

c.setStimuli(mabr.stim.demoStimuli(cfg));     % struct array or StimulusSet
c.Schedule.Strategy    = 'shuffled-cycles';
c.Schedule.Repetitions = 512;
c.Schedule.ISI         = 1/21.1;
c.Schedule.build();                           % required after changing either

c.Session.Subject.ID = 'SUBJ_ID_001';
c.Session.OutputPath = 'C:\data\subj001';     % empty = record without saving

addlistener(c,'BlockReady',      @(~,e) disp(e.Info.block.Label));
addlistener(c,'BlockSaved',      @(~,e) fprintf('saved %s\n',e.Info.file));
addlistener(c,'AlignmentChecked',@(~,e) disp(e.Info.report.Summary));
addlistener(c,'ScheduleComplete',@(~,~) disp('done'));
c.start();                                    % returns immediately; event-driven
```

| Event | Payload | Meaning |
| --- | --- | --- |
| `StateChanged` | `.State` (`ProgState`) | Program flow |
| `MetricsUpdated` | `.Info` = `numSweeps`, `numArtifacts`, `numClean`, `corr` | Live metrics, at the aux rate (`AuxPeriod`, 0.5 s) |
| `BlockReady` | `.Info.block` | A finalized `Block` — fires **once per stimulus** recovered, saved or not |
| `BlockSaved` | `.Info.file` | A file was written (`.abr` or `.stimlog`) — only with an `OutputPath` |
| `AlignmentChecked` | `.Info.report` (`mabr.metrics.alignment_report`) | After every recorded run: recovered onsets held against the plan (`LastAlignment` keeps it) |
| `ScheduleComplete` | — | Done |

**Listen to `BlockReady`, not `BlockSaved`**, in anything that needs the data: it carries the block itself, and a no-output session never raises `BlockSaved` at all. Never busy-wait on controller state — `verify_online_advance` shows how to block until completion in a script when you must.

Public surface: `setStimuli`, `setLivePlot`, `waitUntilReady`, `start`, `pauseAcq`, `resumeAcq`, `stopBlock`, `abort`, `repeatLastBlock`, `liveSnapshot`, `noteContext`; settable `Window`, `AdvanceFcn`, `AdvanceParams`, `Filters`, `Artifacts`, `AmplifierGain`, `AuxPeriod`, `FinalizeTimeout`. The sample rate is not settable on a controller: it captured its Config at construction, so a new rate means a new Config and a new controller.

For an embedded live view, construct `mabr.ui.LivePlot(myPanel)` and hand it over with `setLivePlot` — the container gets the whole view (latest-sweep axes, per-stimulus means, control strip), and the display properties (`Layout` = `overlay`/`separate`/`grid`/`stacked`, `GroupBy`, `TimeBase`, `AmpMode` + `ManualLimit`, `ErrorBand`) are exactly what the strip writes, so a host UI can drive it from its own controls. The controller feeds it statistics through `updateStats` whichever process produced them. `TraceOrganizer.listenTo(c)` subscribes a stacked view to `BlockReady` (one controller at a time — re-pointing, never duplicating), and `mabr.ui.MetricPlot`/`mabr.ui.ProgressMonitor` attach to a controller the same way.

## 6. Using the engine directly ⚙️

For a specialized rig, skip the controller:

```matlab
cfg = mabr.Config;
mabr.pool(1);
eng = mabr.acq.Engine(cfg,false);
eng.waitUntilReady();
addlistener(eng,'BlockCompleted',@(~,~) onDone());
addlistener(eng,'WorkerError',   @(~,e) warning(e.Identifier,'%s',e.Message));

sch = mabr.stim.Schedule(mabr.stim.StimulusSet(stim,cfg),cfg);
sch.Repetitions(:) = 512; sch.ISI = 1/21.1; sch.build();
spec = sch.renderSpec(1);      % spec.Plan is a mabr.stim.PlayPlan
eng.prep(spec); eng.run();
```

You then own finalization — and the simplest correct way to own it is to reuse the same object MABR does: `mabr.compute.Pipeline(cfg)`, `configure` it, and call `finalize(eng.RingBuffer, spec.StimulusIndex)` for the per-stimulus parts (onsets recovered, resampled, split, filtered, judged). **`AcqController.assemble_blocks` is the reference** for turning those parts into `Recording`s and `Block`s — copy its ordering, particularly the truncation to `min(numel(onsets),numel(seq))` that tolerates an early stop. `mabr.metrics.alignment_report(spec.ExpectedOnsets, recoveredOnsets)` is the check worth running on every run. See [[Acquisition Engine]] for the protocol.

## 7. Adding a metric 📏

A pure function in `+metrics`, following its neighbours' conventions (including the shadow-avoiding names — `rms_metric`, `find_peaks`). Call it from `Block.computeMetrics`, `mabr.compute.Pipeline`, an online metric, or all three — never inline in the controller, so live and offline numbers cannot diverge.

## Before you commit ✅

```matlab
run_all_verifications
```

If you touched `mabr.data.io`, `verify_data_roundtrip` protects the offline pipeline's file contract — **a failure there is a breaking change, not a test to update**. A new strategy, criterion or metric is exercised by `verify_custom_strategy`, `verify_custom_advance` and `verify_metric_plot` respectively. New behavior deserves a new `verify_*.m`; anything in `tests/` is auto-discovered by the [[TestRunner|Verification Suite]] window, wired into the suite or not.

---

⬅️ [[Data Model and File Formats]] · ➡️ Next: [[Verification Suite]]
