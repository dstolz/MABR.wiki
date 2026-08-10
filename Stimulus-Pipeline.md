# 🔊 Stimulus Pipeline

> **Track:** 🛠️ Developer · `+mabr/+stim/` — the contract any stimulus source must meet, the stimgen bridge, and how `Schedule` turns a bank into streamed runs.

## The `StimulusSet` contract

A plain **struct array**; each element is **one presentation** of one stimulus — not a repeated train, no ISI padding, no timing channel:

```matlab
stim(i).signal   % [N x 1] required — calibrated waveform for a SINGLE presentation
stim(i).ID       % string  required — names the condition
```

Optional fields MABR interprets:

| Field | Type | Meaning |
| --- | --- | --- |
| `SampleRate` | scalar | Defaults to and **must equal** `Config.DACSampleRate` (192000) |
| `Repetitions` | scalar | Starting repetition count the GUI picks up |
| `Timing` | `[N x 1]` | Explicit timing channel (length must match `signal`); otherwise MABR synthesizes one unit pulse per onset |
| `alternatePolarity` | logical | Successive presentations multiplied `+1,−1,+1,…` — **splits** the repetition count between polarities, never doubles it |
| `informativeParams` | cellstr | The passthrough fields that *identify* this condition; overrides the inference below |

**Every other field passes through untouched** into block metadata and the `.abr`. Left undeclared, `informativeParams` is inferred as every numeric-scalar extra — right for a hand-built bank whose only extras *are* its parameters, wrong for a generator that emits every knob it has: each listed name becomes a **grouping dimension** in the offline pipeline, so a stray `WindowDuration` splits one condition into several. A source that knows which parameters vary should say so.

Name passthrough fields `Frequency` (**kHz**) and `Level` (**dB**) to get filenames matching the offline pipeline's regex.

`StimulusSet.validate` normalizes (`signal`→`single` column, `ID`→char) and throws `mabr:stim:StimulusSet:{notStruct,noSignal,noID,timingLength,badAltPolarity,mixedRates,sampleRate,noStimuli}` — see [[Troubleshooting]] for the user-facing table.

**Provenance, not contract:** `StimulusSet.Source` (`Kind`/`File`/`Calibration`/`Generated`) and `isCalibrated()` exist because a calibrated bank and the demo bank are otherwise indistinguishable once both are struct arrays — a confusion worth being unable to have. Nothing in acquisition reads them; the GUI's bank label and the `.abr`'s `SIG.Calibrated` do.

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
- **Regenerated, not resampled.** `StimType.Fs` defaults to 97656.25 Hz (a TDT rate); the importer sets `Fs = Config.DACSampleRate` on a `copy()` and calls `update_signal()` so each variant is synthesized natively at 192 kHz. This is why it imports *parameters* and never a cached `Signal`.
- **`VariantReselectOnUpdate` is forced false first.** At its default, every `selected_value()` read *outside* an update cycle silently advances the active variant — metadata read after `set_variant_index` would describe a different variant than the waveform generated under it, and an 8 kHz tone gets labelled 16 kHz. The signal is always right; it is the *description* that drifts. `verify_stimgen_import` FFTs every waveform against its own label to prove the pin holds.
- **Unit reconciliation** happens in one place (`buildEntry`): `SoundLevel`→`Level` (dB), `Frequency` Hz→kHz — because `mabr.data.io.buildFilename` reads both by name and unit.
- **Deliberately dropped:** `StimPlay.ISI`, `StimPlayer.ISI`, `SelectionType`, `StimOrder`. MABR owns presentation; adopting a bank must not silently retime a session already configured. `Reps` survives as the starting repetition count — **unless a live player's `ControlVisibility.Reps` shows the host hid the control**, in which case the value is `StimPlay`'s default (20; not an ABR) rather than anyone's choice, and `Schedule.startingRepetitions` supplies 512 instead. A `.spl` from disk carries no such tell and is taken at its word.

### The uncalibrated-bank edge ⚠️

stimgen's `apply_calibration` is a no-op with no calibration loaded — `SoundLevel` never reaches the amplitude, and a 30/60/90 dB series would be three *identical* stimuli. Absolute SPL is unknowable without a measurement, but spacing is not (dB is a ratio), so `fromStimgen`'s `relativeLevels` pass rescales an **entirely** uncalibrated bank relative to its own loudest entry (`10^(ΔdB/20)`, recorded per entry as `LevelScale`, which passes through to the `.abr`). Referencing the top of the bank means this can only *attenuate* — no new clipping risk. A **partly** calibrated bank is left untouched (no common reference exists). Either way `Calibrated` stays false; the GUI warns (naming which case, via the presence of `LevelScale`) rather than refusing.

### Upstream workarounds (do not "fix" in MABR)

- `stimgen.StimCalibration.loadobj` throws (assigns read-only `Engine.MicSensitivity`) and `StimType.fromStruct` calls it unconditionally — so `readBank` restores the stimulus *without* its calibration and reattaches in a `try`. A bank whose calibration cannot revive imports and honestly reports uncalibrated.
- `StimType.fromStruct` does not restore `SoundLevel`/`Duration`/`WindowDuration`/`WindowFcn` (stimgen's own `load_bank` assigns those itself) — `readBank` does the same, or banks would come back silently at class defaults (60 dB, 100 ms).

## `Schedule`: bank → runs → play matrix 🗓️

`mabr.stim.Schedule` turns a `StimulusSet` plus the operator's settings (`ISI`/`ISIMode`/`ISIRange`, `Repetitions`, `Strategy`) into ordered **runs**, and renders each into the 2-channel play matrix.

**Strategies** — all permutations of a fixed multiset (hence *shuffled*, not *random*): `blocked`, `shuffled-blocks` (one run per stimulus); `interleaved`, `shuffled-cycles`, `shuffled` (one intermixed run; `isIntermixed()` true). Cycle-based strategies walk the still-*owed* stimuli, so unequal repetition counts stay spread out.

**ISI** — both settings always held; `ISIMode` picks. `renderSpec` accumulates one interval per presentation (a fresh uniform draw under `'random'`) from the schedule's **private `RandStream`** — rendering never perturbs global `rng`, and `Seed` fixes order *and* timing. Two dependent properties say which number to reason with: `MinISI` (what `overlaps()` and the GUI warning judge — one short draw is enough to collide) and `MeanISI` (what `summary().duration` estimates from — an expectation, not a promise).

**`renderSpec(r)`** — sums each waveform into the signal channel at its onset (overlaps sum, logged); synthesizes the timing channel (one unit pulse per onset, `max`-merged with an entry's explicit `Timing`); brackets with `SilencePad` (0.25 s) and pads to whole frames; **refuses runs exceeding the ring buffer first**, before allocating (`mabr:stim:Schedule:tooLong` beats `MATLAB:nomem`). Returns `PlayMatrix`, `SampleRate`, `ExpectedOnsets`, `StimulusIndex`, `Polarity`, `PlayerChannels`, `RecorderChannels`, `StimulationOnly`, `Meta`.

**Polarity** — an `alternatePolarity` entry's presentations get `+1,−1,+1,…`; the sign is assigned per presentation and travels through shuffling. `runPolarity(r)` and the spec's `Polarity` report the sign at each onset.

**Make-up runs** — `appendMakeup(counts)` appends one-stimulus runs to the end of the plan (a rendered play matrix cannot grow mid-flight); `MakeupLimit` (default 1× = at most double a condition) bounds the total; `dropPendingMakeup()` withdraws unreached make-ups when the artifact `Repeat` policy is cleared mid-schedule; `reset()` drops them all.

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

Pure predicates over a context struct; `context.m` defines the contract (merging `AdvanceParams` with live metrics each tick). Supplied: `num_sweeps`, `corr_threshold` (fires after `minSweeps`, driven by `mabr.metrics.partition_corr`), and `custom_template` (copy-me). `validate.m` is what the GUI's **Custom…** picker checks a user function against before accepting it. Evaluated **only for blocked strategies**. Full guide with a worked example: [[Extending MABR]].

## The calibration adapter 🎤

`mabr.stim.CalibrationAdapter` implements stimgen's `HwAdapter` (`sample_rate()` + `play_and_record(signal)`) against MABR's own path: `Audio.Device`, out on `PlayerChannels(1)`, in on `MicChannel`, at `Config.DACSampleRate`. The rate matters — stimuli are regenerated at the DAC rate and stimgen's `design_filter` is rate-specific, so a calibration measured elsewhere would be applied to signals it does not describe. stimgen's contract is `(1,:) double` both ways, so the adapter transposes outbound. It refuses under `Testing` and while the controller is non-`Idle`, and calls `Engine.releaseDevice()` once per adapter (see [[Acquisition Engine]]).

---

⬅️ [[Acquisition Engine]] · ➡️ Next: [[Data Model and File Formats]]
