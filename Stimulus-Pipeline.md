# 🔊 Stimulus Pipeline

> **Track:** 🛠️ Developer · `+mabr/+stim/` — the contract any stimulus source must meet, the stimgen bridge, and how `Schedule` turns a bank into runs and each run into a `PlayPlan` the worker streams.

```mermaid
flowchart LR
    SRC["struct array · .mat · .spl<br/>stimgen object · demoStimuli"]
    SS["StimulusSet<br/>validated bank"]
    SCH["Schedule<br/>ISI · Repetitions · Strategy"]
    STRAT["built-in strategy<br/>or +strategy custom fcn"]
    RUNS["Runs + Polarities"]
    PP["PlayPlan<br/>(renderSpec)"]
    WK["worker_loop<br/>PlayPlan.range per frame"]

    SRC -->|"StimulusSet(...) / fromFile / fromStimgen"| SS
    SS --> SCH
    STRAT -->|"once per build()"| SCH
    SCH -->|build| RUNS
    RUNS -->|"renderSpec(r)"| PP
    PP -->|"Cmd.Prep"| WK
```

## The `StimulusSet` contract

A plain **struct array**; each element is **one presentation** of one stimulus — not a repeated train, no ISI padding, no timing channel:

```matlab
stim(i).signal   % [N x 1] required — calibrated waveform for a SINGLE presentation
stim(i).ID       % string  required — names the condition
```

Optional fields MABR interprets:

| Field | Type | Meaning |
| --- | --- | --- |
| `SampleRate` | scalar | Defaults to and **must equal** the Config's `DACSampleRate` — the rig's rate (`mabr.AudioSettings.SampleRate`, 192 kHz by default) |
| `Repetitions` | scalar | Starting repetition count the GUI picks up |
| `Timing` | `[N x 1]` | Explicit timing channel (length must match `signal`); otherwise MABR synthesizes one unit pulse over the presentation |
| `alternatePolarity` | logical | Successive presentations multiplied `+1,−1,+1,…` — **splits** the repetition count between polarities, never doubles it |
| `informativeParams` | cellstr | The passthrough fields that *identify* this condition; overrides the inference below |

**Every other field passes through untouched** into block metadata and the `.abr`. Left undeclared, `informativeParams` is inferred as every numeric-scalar extra — right for a hand-built bank whose only extras *are* its parameters, wrong for a generator that emits every knob it has: each listed name becomes a **grouping dimension** in the offline pipeline, so a stray `WindowDuration` splits one condition into several. A source that knows which parameters vary should say so.

Name passthrough fields `Frequency` (**kHz**) and `Level` (**dB**) to get filenames matching the offline pipeline's regex.

[[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] validates and normalizes (`signal`→`single` column, `ID`→char) and throws `mabr:stim:StimulusSet:{notStruct,badEntry,noSignal,noID,timingLength,badAltPolarity,badInformativeParams,badRate,mixedRates,sampleRate,noStimuli}` — see [[Troubleshooting]] for the user-facing table.

**`paramTable(idx)`** is the read side of `informativeParams`: the parameters a set of entries shares, their values as an `[nStim x nP]` matrix, which of them vary across *that* subset, and the units (`kHz`/`dB` for the two the toolbox fixes by name, `''` for everything else rather than a guess). Only numeric scalars are tabulated — it is a table of dimensions to sort, group and shade by. It feeds the live view's labels and grouping, the progress monitor, the online analysis axes, and the `params` field of a custom strategy's context. Pass a **run's** indices when the question is about the run; `meta(i)` still returns an entry's full metadata.

**Provenance, not contract:** `StimulusSet.Source` (`Kind`/`File`/`Calibration`/`Generated`) and `isCalibrated()` exist because a calibrated bank and the demo bank are otherwise indistinguishable once both are struct arrays — a confusion worth being unable to have. Nothing in acquisition reads them; the GUI's bank label, `.mabrcfg` restoration, and the `.abr`'s `SIG.Calibrated` do. `Source` is also what lets a bank be **regenerated at a new sample rate** (`App.retuneStimuli`): `demoStimuli` rebuilds, a stimgen bank re-synthesizes from parameters, and a bank built live in the designer and never saved is left alone with a warning — silently resampling somebody's calibrated bank is a worse answer than asking for it again.

Loading:

```matlab
set = mabr.stim.StimulusSet(stimStructArray);
set = mabr.stim.StimulusSet.fromFile('bank.mat');   % any struct array with signal+ID
set = mabr.stim.StimulusSet.fromFile('bank.spl');   % dispatches to fromStimgen
set = mabr.stim.fromStimgen(stimgen.Tone);          % stimgen objects directly
set = mabr.stim.demoStimuli(cfg,'Frequencies',[8 16],'Levels',[30 60]);  % demo/testing
```

## The stimgen bridge (`fromStimgen`) 🌉

Accepts a `.spl` path, a live `StimPlayer`, a `StimPlay`, or a bare `StimType`, and flattens `StimPlayer.StimPlayObjs` → `StimPlay.StimObj` → variants into one entry per variant. Everything load-bearing about it:

- **One stimgen variant = one MABR entry.** A `Tone` with `Frequency=[8000 16000]`, `SoundLevel=[30 60]` is four variants — already MABR's unit; nothing is reinterpreted.
- **Regenerated, not resampled.** `StimType.Fs` defaults to 97656.25 Hz (a TDT rate); the importer sets `Fs = Config.DACSampleRate` on a `copy()` and calls `update_signal()` so each variant is synthesized natively at the rig's rate. This is why it imports *parameters* and never a cached `Signal` — and why a change of sample rate can re-render a stimgen bank exactly.
- **`VariantReselectOnUpdate` is forced false first.** At its default, every `selected_value()` read *outside* an update cycle silently advances the active variant — metadata read after `set_variant_index` would describe a different variant than the waveform generated under it, and an 8 kHz tone gets labelled 16 kHz. The signal is always right; it is the *description* that drifts. `verify_stimgen_import` FFTs every waveform against its own label to prove the pin holds.
- **Unit reconciliation** happens in one place (`buildEntry`): `SoundLevel`→`Level` (dB), `Frequency` Hz→kHz — because `mabr.data.io.buildFilename` reads both by name and unit.
- **Deliberately dropped:** `StimPlay.ISI`, `StimPlayer.ISI`, `SelectionType`, `StimOrder`. MABR owns presentation; adopting a bank must not silently retime a session already configured (this holds even though `Schedule` now has a `[min max]` jitter range of its own that stimgen's ISI *could* map onto). `Reps` survives as the starting repetition count — **unless a live player's `ControlVisibility.Reps` shows the host hid the control**, in which case the value is `StimPlay`'s default (20; not an ABR) rather than anyone's choice, and `Schedule.startingRepetitions` supplies 512 instead. A `.spl` from disk carries no such tell and is taken at its word.

### The uncalibrated-bank edge ⚠️

stimgen's `apply_calibration` is a no-op with no calibration loaded — `SoundLevel` never reaches the amplitude, and a 30/60/90 dB series would be three *identical* stimuli. Absolute SPL is unknowable without a measurement, but spacing is not (dB is a ratio), so `fromStimgen`'s `relativeLevels` pass rescales an **entirely** uncalibrated bank relative to its own loudest entry (`10^(ΔdB/20)`, recorded per entry as `LevelScale`, which passes through to the `.abr`). Referencing the top of the bank means this can only *attenuate* — no new clipping risk. A **partly** calibrated bank is left untouched (no common reference exists). Either way `Calibrated` stays false; the GUI warns (naming which case, via the presence of `LevelScale`) rather than refusing.

### Upstream workarounds (do not "fix" in MABR)

- `StimType.fromStruct` calls `stimgen.StimCalibration.loadobj` unconditionally. `loadobj` used to throw (it assigned the read-only `Engine.MicSensitivity`; fixed at the current submodule pin), so `readBank` restores the stimulus *without* its calibration and reattaches it separately in a `try`. The split is kept because the isolation is the point: on any `loadobj` failure — an older submodule checkout included — a bank whose calibration cannot be revived imports and honestly reports itself uncalibrated rather than becoming unloadable.
- `StimType.fromStruct` does not restore `SoundLevel`/`Duration`/`WindowDuration`/`WindowFcn` (stimgen's own `load_bank` assigns those itself) — `readBank` does the same, or banks would come back silently at class defaults (60 dB, 100 ms).
- stimgen's `apply_calibration` now asserts that a **filter-type** calibration runs at the rate its FIR was designed at, and `fromStimgen` forces `Config.DACSampleRate` — so a bank whose filter calibration was measured at another rate refuses to import. `fromStimgen` translates that into `mabr:stim:fromStimgen:calibrationRate`, naming what a MABR user can do: recalibrate through **Settings ▸ Calibration…** (which measures at the DAC rate) or redesign the filter with `design_filter(...,SampleRate=192000)`. Tone/click LUTs are in Hz and volts and need no re-measuring.

## `Schedule`: bank → runs → `PlayPlan` 🗓️

[[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] turns a `StimulusSet` plus the operator's settings (`ISI`/`ISIMode`/`ISIRange`, `Repetitions`, `Strategy`) into ordered **runs** (`Runs`, with a parallel `Polarities`), and renders each into a `mabr.stim.PlayPlan`.

### Strategies

Six values of `Strategy`:

| Strategy | Runs | Shape |
| --- | --- | --- |
| `blocked` | one per stimulus | `A A A … / B B B … / C C C …`, in array order |
| `shuffled-blocks` | one per stimulus | same, the order of the runs shuffled |
| `interleaved` | one | `A B C A B C …`; an entry drops out of later cycles once it has its count |
| `shuffled-cycles` | one | as interleaved, each cycle shuffled independently |
| `shuffled` | one | the whole multiset shuffled uniformly |
| `custom` | whatever your function returns | see [Custom strategies](#custom-strategies-stimstrategy) below |

The five built-ins are permutations of a **fixed multiset** (hence *shuffled*, not *random*): every entry is presented exactly its repetition count. Cycle-based strategies walk the still-*owed* stimuli, so unequal repetition counts stay spread out. The last three **intermix** stimuli inside one run.

**`isIntermixed()` asks the plan, not the name.** For the built-ins the answer follows from the strategy; for `custom` the *method* inspects the built `Runs` and answers true only if some run holds more than one stimulus, while the *static* (all a caller holding no plan has) answers true conservatively. A custom strategy emitting one stimulus per run therefore keeps the correlation early-stop and the Repeat button. `App.PlanIntermixed` caches what the last successfully built plan said, so the GUI's enables are truthful rather than merely safe.

### Custom strategies (`+stim/+strategy`)

The same shape of extension point as an advance criterion:

| File | Role |
| --- | --- |
| `context.m` | builds the one struct the user's function is called with: `numStimuli`, `repetitions`, `alternatePolarity`, `IDs`, `durations`, `params` (the bank's `paramTable`), `sampleRate`, `isi`/`isiMode`/`isiRange`/`minISI`/`meanISI`, `silencePad`, `maxRunSamples`, `randStream`, plus every field of `Schedule.StrategyParams` |
| `normalize.m` | the one place the accepted return shapes (a vector = one run; a cell of vectors = several runs; a struct with `.Runs` and optional `.Polarities`) become the canonical `Runs`/`Polarities` cells |
| `validate.m` | runs the function on `sampleContext`'s representative design and refuses a malformed one at selection time |
| `sampleContext.m` | a Frequency × Level bank with unequal repetition counts and one alternating entry — what the validator and a user at the command line try a strategy against |
| `custom_template.m` | the copy-me stereotype and a real strategy: one run per condition, grouped by frequency, loudest first |

`Schedule.StrategyFcn` is called **once per `build()`** — never during acquisition, so it may be as expensive as it likes and cannot react to data (that is an advance criterion's job). Three decisions in it are load-bearing:

- **Polarity is assigned, not asked for.** The k-th presentation of an alternating entry is inverted for even k, counted *across the whole plan* rather than restarted per run — which reproduces all three built-in polarity assignments bit-for-bit (`verify_custom_strategy` replays each built-in's own sequence through a custom strategy to prove it) and keeps an entry spread over several runs balanced.
- **The repetition invariant is warned about, never enforced.** Departing on purpose is a legitimate reason to write a strategy; structural faults — an index off the end of the bank, a non-integer, a polarity that is not ±1 — are errors (`mabr:stim:strategy:*`), since no design intends them.
- **No silent fallback.** `Strategy = 'custom'` with no `StrategyFcn` is refused (`mabr:stim:Schedule:noStrategyFcn`), and a function that throws is re-thrown as `mabr:stim:Schedule:strategyFcn` naming it. `strategyLabel()` is what a record says — `custom: my_ordering` — and is written into a `.stimlog`'s `Presentation.Strategy`.

The GUI mirrors the advance criterion: a **Custom function…** item in the Strategy dropdown, the file's folder onto the path, `validate` before acceptance, a `Custom: <name>` item, and the choice saved **by file** in a `.mabrcfg`. A worked guide with examples is in [[Extending MABR]].

### ISI

Both settings are always held and `ISIMode` picks: `'fixed'` uses `ISI` (default `1/21.1` s, onsets on a strict grid), `'random'` draws each interval uniformly from `ISIRange` = `[min max]` s so the presentation rate carries no periodicity of its own. The GUI's **Random** checkbox *is* `ISIMode`, so turning randomization off and on cannot lose the range. `renderSpec` accumulates one interval per presentation (a cumulative sum, not a multiple of a period) from the schedule's **private `RandStream`** — rendering never perturbs global `rng`, and `Seed` fixes order *and* timing. Two dependent properties say which number to reason with: **`MinISI`** (what `overlaps()` and the GUI warning judge — one short draw is enough to collide) and **`MeanISI`** (what `summary().duration` estimates from — an expectation, not a promise). Nothing downstream cares about the spacing: the timing channel marks every onset, and the realized intervals survive in each file's `ADC.SweepOnsets`.

### `renderSpec(r)`

Builds the Prep payload for run `r` — without allocating a play matrix:

1. Accumulates the onsets, brackets them with `SilencePad` (0.25 s), and rounds the run up to whole frames.
2. **Refuses runs exceeding the ring buffer first**, before building anything (`mabr:stim:Schedule:tooLong` beats `MATLAB:nomem`).
3. Logs an overlap warning when the longest stimulus exceeds `MinISI` — overlapping presentations are summed.
4. Builds a [[mabr.stim.PlayPlan|mabr.stim.PlayPlan-Class-Reference]] from the waveforms and timing channels of the stimuli **present in the run**, the onset list, and the per-onset index and polarity.

It returns `Plan`, `SampleRate`, `ExpectedOnsets`, `StimulusIndex`, `Polarity`, `PlayerChannels`, `RecorderChannels`, `StimulationOnly`, `TestingFrameDelay`, `Meta`, and `Device` when set. The Schedule constructor refuses a bank whose rate differs from the Config's (`mabr:stim:Schedule:sampleRate`).

### `PlayPlan`

A run is a handful of waveforms placed at a list of onsets with a sign at each, and any frame of it is the sum of the few presentations that overlap that frame — so the `[N x 2]` matrix never needs to exist. `range(i0,i1)` returns `[signal timing]` for those samples, performing **the same summation in the same presentation order** as a whole-matrix render: each presentation adds `pol·w` to column 1 and either sets column 2 to 1 over its span or takes the max with its explicit `Timing`. Concatenating `range()` over any frame boundaries is bit-identical to `matrix()`, and a private cursor makes a sequential walk O(1) per frame. `fromMatrix(X)` wraps an explicit matrix for hand-built blocks (the timing self-test, the tests); `fromSpec(spec)` picks whichever the spec carries. Covered by `verify_play_plan`.

### Polarity, make-up and repeats

- **Polarity** — an `alternatePolarity` entry's presentations get `+1,−1,+1,…`; the sign is assigned per presentation and travels through shuffling. `runPolarity(r)` and the spec's `Polarity` report the sign at each onset.
- **Make-up runs** — `appendMakeup(counts)` appends one-stimulus runs to the end of the plan (a run's plan is fixed before streaming and cannot grow mid-flight); `MakeupLimit` (default 1× = at most double a condition) bounds the total; `dropPendingMakeup()` withdraws unreached make-ups when the artifact `Repeat` policy is cleared mid-schedule and refunds their budget.
- **Manual repeats** — `repeatRun(stimIndex)` (the GUI's Repeat button, via `AcqController.repeatLastBlock`) appends the same shape of run on the user's request; it is not bounded by `MakeupLimit` and is tracked in `IsRepeat`, separately from `IsMakeup`. `reset()` drops both kinds.

Programmatic use:

```matlab
sch = mabr.stim.Schedule(set, mabr.Config);
sch.ISI = 0.0474; sch.Strategy = 'shuffled-cycles'; sch.Repetitions(:) = 512;
sch.build();                    % required after changing Repetitions/Strategy
s = sch.summary();              % numRuns, presentations, duration, intermixed
spec = sch.renderSpec(sch.current());   % → engine.prep(spec)
sch.recordRun(r, counts); r = sch.advance();   % [] when complete
```

## Advance criteria (`+stim/+advance/`) 🎯

Pure predicates over a context struct; `context.m` defines the contract (merging `AdvanceParams` with live metrics each tick). Supplied: `num_sweeps`, `corr_threshold` (fires after `minSweeps`, driven by `mabr.metrics.partition_corr`), and `custom_template` (copy-me). `validate.m` is what the GUI's **Custom…** picker checks a user function against before accepting it. Evaluated **only for runs that hold one stimulus** — `isIntermixed()` false. With the compute workers on, the metrics a criterion judges come from the DSP worker's published statistics; the criterion itself always runs in the GUI process. Full guide with a worked example: [[Extending MABR]].

## The calibration adapter 🎤

[[mabr.stim.CalibrationAdapter|mabr.stim.CalibrationAdapter-Class-Reference]] implements stimgen's `HwAdapter` (`sample_rate()` + `play_and_record(signal)`) against MABR's own path: `Audio.Device`, out on `PlayerChannels(1)`, in on `MicChannel` (deliberately separate from `RecorderChannels(1)` — acquisition records an electrode where calibration records a mic), at `Config.DACSampleRate`. The rate matters — stimuli are regenerated at the DAC rate and stimgen's `design_filter` is rate-specific, so a calibration measured elsewhere would be applied to signals it does not describe. stimgen's contract is `(1,:) double` both ways, so the adapter transposes outbound. It refuses under Test Mode (loopback would measure the excitation fed back to itself) and while the controller is non-`Idle`, and calls `Engine.releaseDevice()` once per adapter (see [[Acquisition Engine]]).

---

⬅️ [[Compute Workers]] · ➡️ Next: [[Data Model and File Formats]]
