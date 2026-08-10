# 🧩 Extending MABR

> **Track:** 🛠️ Developer · The extension points, in order of how often they are used: supplying stimuli, defining when a run ends, building a different front end, driving the engine raw, and adding metrics.

## 1. Supplying stimuli

The main integration point, and deliberately small: **you supply single calibrated waveforms; MABR decides how they are presented.**

```matlab
stim(1).signal = [...];          % one presentation, calibrated, 192 kHz
stim(1).ID     = "8kHz_60dB";
stim(1).Frequency = 8;           % kHz → SIG.Frequency, filename, grouping dim
stim(1).Level     = 60;          % dB  → SIG.Level,     filename, grouping dim
stim(1).informativeParams = {'Frequency','Level'};   % declare what varies
stim(1).WindowDuration    = 0.002;                   % carried, NOT a dimension
```

Save the struct array in a `.mat` and **Load bank…** picks it up, or headlessly `mabr.stim.StimulusSet(stim)`. The full field table, validation rules, and the inference `informativeParams` overrides are on [[Stimulus Pipeline]]; `mabr.stim.demoStimuli` is a complete worked example — read it before writing your own. If your source is stimgen, `fromStimgen` already does everything right (including two subtle things a naive bridge would get wrong — regenerate at the DAC rate rather than resample, and pin the variant selector before reading metadata back).

## 2. Defining when a run ends 🎯

An advance criterion is a **pure predicate over a context struct**:

```matlab
function done = my_criterion(ctx)    % one struct in, one logical out
```

`mabr.stim.advance.context` builds `ctx` each ~20 Hz tick by merging your tuning parameters (`AdvanceParams`) with live metrics:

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

Rules: **always include a hard cap** (a criterion that never fires runs to the scheduled repetitions); **keep it cheap and side-effect-free** (20 Hz, GUI thread — if you need a metric the controller doesn't compute, add it to the tick from a `+metrics` function, don't recompute in the predicate). Criteria run **only for blocked strategies** — an intermixed run pools conditions, so a correlation over it is meaningless and stopping it early unbalances the design; the controller skips the criterion and the GUI greys the control.

**From the GUI:** the Advance dropdown's **Custom…** item browses to your `.m` file, puts its folder on the path, and validates it against the contract (`mabr.stim.advance.validate`) before accepting — a malformed function is refused at selection, not 20 times a second mid-run. Start from `+mabr/+stim/+advance/custom_template.m`.

## 3. Building a different front end 🖼️

`AcqController` is the whole program; `App` is one view of it. Drive the controller, listen to its events:

```matlab
cfg = mabr.Config;
c   = mabr.ui.AcqController(cfg,true);        % true = loopback/testing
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
addlistener(c,'ScheduleComplete',@(~,~) disp('done'));
c.start();                                    % returns immediately; event-driven
```

| Event | Payload | Meaning |
| --- | --- | --- |
| `StateChanged` | `.State` (`ProgState`) | Program flow |
| `MetricsUpdated` | `.Info` = `numSweeps`, `corr` | Live metrics |
| `BlockReady` | `.Info.block` | A finalized `Block` — fires **once per stimulus** recovered, saved or not |
| `BlockSaved` | `.Info.file` | A file was written (`.abr` or `.stimlog`) — only with an `OutputPath` |
| `ScheduleComplete` | — | Done |

**Listen to `BlockReady`, not `BlockSaved`**, in anything that needs the data: it carries the block itself, and a no-output session never raises `BlockSaved` at all. Never busy-wait on controller state — `verify_online_advance` shows how to block until completion in a script when you must.

Public surface: `setStimuli`, `setLivePlot`, `waitUntilReady`, `start`, `pauseAcq`, `resumeAcq`, `stopBlock`, `abort`; settable `Window`, `AdvanceFcn`, `AdvanceParams`, `Filters`, `Artifacts`.

For an embedded live view, construct `mabr.ui.LivePlot(myPanel)` and hand it over with `setLivePlot` — the container gets the whole view (latest-sweep axes, per-stimulus means, control strip), and the display properties (`Layout`, `TimeBase`, `AmpMode`, `ManualLimit`) are exactly what the strip writes, so a host UI can drive it from its own controls. `TraceOrganizer.listenTo(c)` subscribes a stacked view to `BlockReady` (one controller at a time — re-pointing, never duplicating).

## 4. Using the engine directly ⚙️

For a specialized rig, skip the controller:

```matlab
eng = mabr.acq.Engine(mabr.Config,false);
eng.waitUntilReady();
addlistener(eng,'BlockCompleted',@(~,~) onDone());
addlistener(eng,'WorkerError',   @(~,e) warning(e.Identifier,'%s',e.Message));

sch = mabr.stim.Schedule(mabr.stim.StimulusSet(stim));
sch.Repetitions = 512; sch.ISI = 1/21.1; sch.build();
eng.prep(sch.renderSpec(1)); eng.run();
```

You then own finalization: read the ring buffer, find onsets, pair with `spec.StimulusIndex`, decimate, build a `Recording` per stimulus, save. **`AcqController.finalize_run` is the reference implementation** — copy its ordering, particularly the `max(1,…)` floor on decimated onsets and the truncation to `min(numel(onsets),numel(seq))` that tolerates an early stop.

## 5. Adding a metric 📏

A pure function in `+metrics`, following its neighbours' conventions (including the shadow-avoiding names — `rms_metric`, `find_peaks`). Call it from `Block.computeMetrics`, the live tick, or both — never inline in the controller, so live and offline numbers cannot diverge.

## Before you commit ✅

```matlab
run_all_verifications
```

If you touched `mabr.data.io`, `verify_data_roundtrip` protects the offline pipeline's file contract — **a failure there is a breaking change, not a test to update**. New behavior deserves a new `verify_*.m`; anything in `tests/` is auto-discovered by the [[Verification Suite|TestRunner]] window, wired into the suite or not.

---

⬅️ [[Data Model and File Formats]] · ➡️ Next: [[Verification Suite]]
