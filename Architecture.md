# 🏛️ Architecture

> **Track:** 🛠️ Developer · The shape of the system and the reasoning behind its boundaries.

MABR does one job: play a pre-computed stimulus, record the response in lock-step, and save the result in a form the analysis pipeline can read. Everything is arranged around that.

```
   external stimulus package          (not part of MABR)
              │  calibrated waveforms
              ▼
   ┌──────────────────────┐
   │  +stim               │  what to play, in what order
   └──────────┬───────────┘
              │  play matrix (signal + timing)
              ▼
   ┌──────────────────────┐    commands ──►  ┌────────────────────┐
   │  +ui/AcqController   │                  │  parpool worker    │
   │  (GUI process)       │  ◄── state       │  +acq/worker_loop  │
   └──────────┬───────────┘                  └─────────┬──────────┘
              │                                        │ recorded samples
              │  ◄──────── memory-mapped ring buffer ──┘
              ▼
   ┌──────────────────────┐
   │  +data               │  Recording → Block → Session → .abr
   └──────────┬───────────┘
              ▼
      abr_analysis/  (separate, function-based, unchanged)
```

Two processes, two channels between them: **control and state travel as messages** over parallel queues; **bulk sample data travels through one memory-mapped ring buffer**. Nothing else is shared. Details of the right-hand side: [[Acquisition Engine]].

## The boundaries — and why they are where they are

### MABR does not generate or calibrate stimuli

An external package supplies pre-computed, calibrated waveforms through the [[StimulusSet contract|Stimulus Pipeline]] — a struct array in which each entry is **one presentation** (`signal` + `ID`). This is the single most important boundary in the system: it keeps acoustic calibration — rig-specific, time-varying, needing its own validation — out of the acquisition path entirely.

**stimgen** fills that role as an optional submodule, but it does not move the boundary — it sits on the far side of it. `mabr.stim.fromStimgen` converts a stimgen bank into the same struct array any other source would supply, and nothing downstream of `StimulusSet` knows which it got. The dependency is optional in both directions: MABR passes its test suite without stimgen, and stimgen has no idea MABR exists.

Calibration crosses the boundary in the one direction that has to work: **stimgen measures the speaker, MABR provides the speaker.** `mabr.stim.CalibrationAdapter` implements stimgen's two-method `HwAdapter` contract (`sample_rate`, `play_and_record`) against MABR's ASIO device and channel map, so a calibration describes the signal chain the experiment actually uses. MABR deliberately does *not* implement stimgen's `HardwareHost` — that is a TDT/RPvds playback protocol, and playback belongs to MABR's own worker.

### MABR owns presentation entirely

The boundary is drawn at *what the sound is*, not *when it is played*. ISI (fixed or randomized), repetition counts, ordering strategy, and polarity alternation are all decided by `mabr.stim.Schedule` from operator settings. A stimulus package that also chose timing would make experimental design a property of a calibration artifact — exactly backwards. This is why `fromStimgen` deliberately **drops** stimgen's ISI/ordering fields on import.

### MABR owns the timing-pulse channel

`Schedule` synthesizes one unit pulse per onset and pairs it with the signal to form the 2-channel play matrix. The pulse is recorded back on the second input channel, and **sweep extraction keys off the recorded pulses** — so sweeps are cut where stimuli actually played, not where they were nominally scheduled. Clock drift, driver latency, and ISI jitter all cancel out of the analysis by construction. This is also why a broken loop-back cable is a refuse-to-start error rather than a mystery: see the timing self-test in [[Acquisition Engine]].

### One file per condition, whatever the ordering

A run may intermix stimuli, so `Schedule.renderSpec` records which stimulus fired at each onset (`StimulusIndex`). `AcqController.finalize_run` pairs recorded onsets with that sequence and de-interleaves at save time — the offline pipeline never learns that interleaving happened.

### Offline analysis is a separate program

`abr_analysis/` is function-based, authored separately, and untouched by the rewrite. The coupling is the `.abr` format and filename convention — documented in [[Data Model and File Formats]] and **enforced by `verify_data_roundtrip`**.

## Program flow 🚦

One explicit state enum, `mabr.ui.ProgState`, drives the schedule:

```
Idle → PrepBlock → Acquire → BlockComplete → AdvanceBlock → (next run)
                                     └──────────────────► SchedComplete
                            any → Error
```

Transitions are driven by engine events and user actions. No global state, no polling of shared memory. `AcqController` runs exactly **one timer** (~20 Hz), and it exists only to refresh the live view and evaluate the advance criterion.

`AcqController` is the program; `App` is one view of it (and is deliberately dumb — it forwards button presses and repaints labels from events, holding no acquisition state of its own). The controller's events — `StateChanged`, `MetricsUpdated`, `BlockReady`, `BlockSaved`, `ScheduleComplete` — are the whole integration surface for a different front end: see [[Extending MABR]].

## The data model, briefly

`Recording` (value, one channel + sweep bookkeeping, cycle-free) → `Block` (value, one condition's result) → `Session` (handle, the queue and results). Filtering is explicit and opt-in; artifact flags mark but never delete. Full detail: [[Data Model and File Formats]].

## Metrics as pure functions

Anything computed from sweeps lives in `+metrics` as a small pure function — `find_timing_onsets`, `extract_sweeps`, `partition_corr`, `mean_pairwise_corr`, `snr`, `rms_metric`, `find_peaks`, `detect_artifacts`. `Block.computeMetrics` and the live tick call the *same functions*, so live and final numbers cannot disagree. The one impure-looking case, `extract_sweeps`, reads the ring buffer but takes its cursor as explicit in/out state — deterministic and testable.

## What this replaced 🪦

The legacy design ran acquisition in a second `matlab.exe` spawned via `system(...)`: WMIC PID polls for liveness, configuration through `info.mat`, the stimulus as `dac.wav`, commands and state multiplexed through a `mabr_com.dat` memmap, and `while … pause(0.01)` busy-waits throughout. It also documented outright that stopping a block early mid-stream was *"NOT CURRENTLY POSSIBLE"* — the per-frame command poll in the new worker is what made the online advance criterion real. The `+abr` package was retired at cutover; git history and the `master` branch keep it recoverable.

---

➡️ Next: [[Acquisition Engine]]
