# ✅ Verification Suite

> **Track:** 🛠️ Developer (and any user who wants proof their install works) · Everything in `tests/` runs in [[Test Mode]] (loopback) — **no audio device required**.

## Run it

**Command window:**

```matlab
cd tests
run_all_verifications
```

```text
== verify_logging ==
  ...
==== 30 / 30 verifications passed ====
```

**GUI:** **Help ▸ Verification Tests…** opens the TestRunner (`mabr.ui.TestRunner`) — every `verify_*.m` in `tests/`, a tick box each, verdicts, timings, and each test's full console output in the pane below:

![The TestRunner window](images/test-runner.png)

The list is **discovered, not declared**: every `verify_*.m` on disk becomes a row, ordered by parsing the `@verify_…` calls out of `run_all_verifications.m` so the two cannot disagree, with unwired scripts falling in after — a test that exists is a test the window offers. A test **passes by returning without throwing**; output is captured per test with `evalc`, with the `try`/`catch` *inside* the captured region, so a failure keeps what the test printed before it threw.

Worth knowing:

- **The first run is slow** — the parallel pool has to start. Most scripts need the Parallel Computing Toolbox because they exercise the real engine on a real worker; the ones that do not are `verify_logging`, `verify_isi_jitter`, `verify_analysis`, `verify_filters`, `verify_live_plot`, `verify_progress_monitor`, `verify_metric_plot`, `verify_trace_organizer`, `verify_trace_inspector`, `verify_audio_settings` and `verify_view_prefs`.
- **Scripts that touch preferences put them back.** Anything that reads or writes `MABR` prefs (artifacts, filters, audio, views, window positions, the log directory) saves the user's own and restores them, error exit included.
- **Stop is cooperative** — MATLAB is inside the test, so Stop takes effect between tests. Closing mid-run defers teardown rather than yanking the window out from under a running test.
- **Use the rig for the timing loop-back** is the one opt-in that touches hardware (below).
- The menu item locks while a schedule runs — the suite builds its own engine, workers, and pool, and cannot share the rig with an acquisition in flight.

## The scripts

In suite order (`run_all_verifications.m` is the source of truth):

| Script | Verifies |
| --- | --- |
| `verify_logging` | **First**, because everything after it logs. The granary wiring (`LogRoot`, `PrefGroup`, `FacadeFiles`), every calling shape the call sites use, caller attribution read back out of the file, the literal-text format policy, the two independent verbosity gates, one record per exception, and MABR still printing with the submodule off the path. Writes its probes to a temporary log. Does **not** skip without granary — granary is required |
| `verify_isi_jitter` | Fixed ISI lands on its grid; randomized ISI draws inside its range; `MinISI`/`MeanISI`; the timing channel still marks every onset |
| `verify_play_plan` | `mabr.stim.PlayPlan`: frames synthesized on demand are **bit-identical** to a whole-matrix render (overlaps, polarity, explicit and synthesized timing), and the worker streams from one |
| `verify_engine_loopback` | Worker starts, streams a run, frames come back through the ring buffer; `Pause`/`Stop`/`Kill` honoured within about one frame |
| `verify_data_roundtrip` | A `Block` written by `writeABR` reads back **through the offline pipeline's field set** and filename regex — the file-contract guard |
| `verify_legacy_import` | Legacy `ABR_Data` structs (incl. sigProp-style `SIG`) import into the new model |
| `verify_analysis` | The offline analysis classes (`+mabr/+analysis`): a synthetic session taken through parse, segment, reject, detect, threshold, grid, plot, save and reload, with thresholds checked against the level the response was built to appear at |
| `verify_online_advance` | The correlation criterion stops a blocked run early, mid-stream; an intermixed run is de-interleaved into one `Block` per stimulus and plays to completion |
| `verify_custom_advance` | The custom advance-function contract: context, validator, template, and a file-resolved criterion stopping early |
| `verify_custom_strategy` | The custom presentation-strategy contract: context, the accepted return shapes, the validator, the template, **polarity parity with the built-ins**, and a file-resolved strategy driving the run order |
| `verify_artifact_rejection` | Voltage/RMS criteria, their prefs, flags aligned with `SweepOnsets` through the writer, and make-up runs that always terminate |
| `verify_filters` | The display chain has the corners it claims — and never reaches the saved trace |
| `verify_live_plot` | Per-stimulus means, time base, amplitude scaling, control strip, parameter-aware labelling/ordering/grouping, Grid/Stacked layouts, SD/SEM/CI bands, and that `render` survives re-entry under a live timer |
| `verify_live_refresh` | The two-timer split: `LiveTimer` and `AuxTimer` exist and differ, `AuxPeriod` retunes a running timer, and with the progress and analysis windows attached the slow work is served at `AuxPeriod`, not the live rate |
| `verify_compute_worker` | The publish buffers; a run served by the DSP worker with no in-process DSP; **bit-identical** statistics and finalization against the in-process pipeline; priorities; the metrics worker, slots, a hung custom metric contained; a DSP worker lost mid-run. Worker parts **skip and pass** where the pool cannot hold three workers |
| `verify_stimulus_alignment` | The correspondence everything else rests on — the samples at the onset a timing pulse marks **are** the stimulus the schedule placed there. Plan, recording, de-interleaving, metrics (through `evaluateJobs` *and* a real `MetricPlot`), live statistics, the live path slice by slice, polarity, and the same through the compute workers. Also a rig diagnostic (below) |
| `verify_test_mode` | Test Mode: the stimulus copied into the ring buffer, the alignment report drawn after every run — including that it can **fail** — and the `TestMode` mark on blocks and `.abr` files |
| `verify_progress_monitor` | The progress tally, simple/bar/heat-map views, counts vs percent, and mid-run attribution (through `mabrtest.FakeController`) |
| `verify_metric_plot` | Online analysis: the metric library and its contract, per-condition values, the plot adapting to 0/1/2 parameters, live conditions, the right-click aesthetics, and two independent windows |
| `verify_trace_organizer` | Scaling, spacing, selection, marking, `.torg` round-trip, `listenTo` wiring |
| `verify_trace_inspector` | Window-based peak detection, placement, seeding, transfer-on-apply |
| `verify_notes` | Session notes: run/sweep stamping, the editable log, the plain-text `.notes` journal, and the notebook reaching the `.abr`, the `.stimlog` and a `.torg` |
| `verify_audio_settings` | Device/channel settings, sample rate and amplifier gain: defaults, prefs, a device query that cannot throw, schedule wiring |
| `verify_view_prefs` | What MABR recalls between sessions beyond those settings: `mabr.ViewPolicy`, the window layout as one snapshot, the live and analysis views' look |
| `verify_stimgen_import` | stimgen bank → `StimulusSet`: one variant per entry, regenerated at the DAC rate, declared `informativeParams`, `.spl` round-trip, 30/60 dB entries exactly 30 dB apart, and an **FFT of every waveform against its own label**. **Skips and passes** without the submodule — a suite must not fail over an optional dependency nobody fetched |
| `verify_stimulation_only` | The no-recording mode: the setting, the flag on the render spec, a schedule running to completion with no loop-back, no blocks, and a `.stimlog` with honest early-stop bookkeeping |
| `verify_timing_selftest` | The pre-run loop-back self-test catches a dead cable without regressing a normal Start |
| `verify_timing_loopback` | Timing pulse recovery: count, jitter, clock drift, detection margin. Also the rig diagnostic (below) |
| `verify_test_runner` | The TestRunner window itself: discovery, ordering, capture, verdicts (bounded nesting — the run it drives is `verify_filters`) |
| `verify_shutdown_pool` | `mabr.shutdownPool` deletes an idle pool and **declines a busy one**. **Last**, deliberately: it ends with no pool open, so anything after it would pay the relaunch |

Each runs standalone. The helpers in `tests/+mabrtest` — `FakeController` (drives a viewer without an engine), `GrowingRing` (replays a completed recording a slice at a time, so slice boundaries land where the test wants rather than where a 20 Hz timer fell), `BlockNotifier`, `hang` — are shared across scripts.

### The regression worth knowing about

`verify_stimulus_alignment`'s live-path part is the one that earned its keep. Extracting a finished block in one call and extracting it in forty slices are different code — `extract_sweeps` keeps a cursor — and only the second sees a timing pulse straddling a slice boundary. Driven through `GrowingRing`, it found a boundary more than the shadow interval into a pulse counting that pulse twice: **56 sweeps for 48 presentations**. The live count over-read, every later sweep was attributed to the wrong presentation, and the advance criterion fired early; saved files were never affected. Test the incremental path incrementally. See [[Acquisition Engine]] § Sweep extraction.

## The rig diagnostics 🔌

The suite is hardware-free by construction. Two scripts double as diagnostics for the machine that has the hardware, taking the device and channel map from your saved audio settings:

```matlab
verify_timing_loopback('Testing',false)                  % pulse recovery, latency, jitter, drift, margin
verify_timing_loopback('Testing',false,'PulseRate',200)  % sweep to find where a device drops pulses
verify_timing_loopback('Testing',false,'Corrupt',true)   % prove the measurement responds to a known defect
verify_stimulus_alignment('Testing',false)               % onset latency, attribution, metrics on the real chain
```

`verify_timing_loopback` characterizes pulse recovery, latency, jitter, clock drift, and the amplitude margin against the hard-coded 0.1 detection threshold in `find_timing_onsets`; its `MaxJitter` line (50 µs) is the same tolerance `AcqController.alignmentCheck` applies after every recorded run, so MABR and its diagnostic cannot disagree about whether a rig is healthy. `verify_stimulus_alignment('Testing',false)` asserts a *constant* onset offset — reporting the loop-back latency — rather than zero, and skips the bit-exact waveform comparison, since what returns through a converter is not what went out; run it after rewiring a rig or changing a sample rate. The TestRunner's **Use the rig for the timing loop-back** checkbox runs the first of these.

## Test Mode is not test-only plumbing

Test Mode is the GUI's default (`mabr.AudioSettings.Testing`; `mabr.acq.Engine(cfg,true)` or `mabr.ui.AcqController(cfg,true)` programmatically): no device is opened and each played frame is copied straight into the ring buffer, signal and timing columns alike, exercising the full engine, schedule, extraction, compute, artifact, and save paths. Because the samples at an onset are by construction the stimulus, it is also a check of the plan–recording correspondence — see [[Test Mode]]. `Schedule.TestingFrameDelay` (s/frame) paces loopback against a running deadline for tests needing wall-clock realism; it has no effect on hardware.

## Writing a new verification ✍️

The contract, in full: a function `verify_<thing>()` in `tests/` that **returns on success and throws on failure** (plain `assert` with a message), needs no hardware and no user interaction, cleans up after itself (`onCleanup`; restore any prefs it touches), and prints what it is checking as it goes. Drop it in `tests/` and the TestRunner offers it immediately; add an `@verify_<thing>` call to `run_all_verifications.m` to wire it into the ordered suite (before `verify_shutdown_pool`).

Conventions that keep tests deterministic:

- **Construct in Test Mode** — `testing = true` — and build controllers **without** compute workers unless the workers are what you are testing; that is the in-process path by construction. Size the pool with `mabr.pool` first when you do want them.
- **Pace loopback with `TestingFrameDelay`** when the live timer must get a look in; without a device the loop otherwise runs as fast as MATLAB can copy frames.
- **Set `Schedule.Seed`** for a reproducible order (and, under random ISI, timing).
- **Reuse one `AcqController` across phases** — a second `Engine` maps the same ring-buffer files and contends for the pool.
- **Test that a check can fail.** A verdict that cannot come back negative is not a check; `verify_test_mode` corrupts its onsets on purpose for exactly this reason.

---

⬅️ [[Extending MABR]] · 🏠 [[Home]]
