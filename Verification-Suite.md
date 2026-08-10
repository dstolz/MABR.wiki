# ✅ Verification Suite

> **Track:** 🛠️ Developer (and any user who wants proof their install works) · Everything in `tests/` runs in TESTING loopback mode — **no audio device required**.

## Run it

**Command window:**

```matlab
cd tests
run_all_verifications
```

**GUI:** **Help ▸ Verification Tests…** opens the TestRunner — every `verify_*.m` in `tests/`, a tick box each, verdicts, timings, and each test's full console output in the pane below:

![The TestRunner window](images/test-runner.png)

The list is **discovered, not declared**: every `verify_*.m` on disk becomes a row, ordered by parsing the calls out of `run_all_verifications.m` so the two cannot disagree, with unwired scripts falling in after — a test that exists is a test the window offers. A test **passes by returning without throwing**; output is captured per test with the `try`/`catch` *inside* the captured region, so a failure keeps what the test printed before it threw.

Worth knowing:

- **Stop is cooperative** — MATLAB is inside the test, so Stop takes effect between tests. Closing mid-run defers teardown rather than yanking the window out from under a running test.
- **Use the rig for the timing loop-back** is the one opt-in that touches hardware (below).
- The menu item locks while a schedule runs — the suite builds its own engine, worker, and pool, and cannot share the rig with an acquisition in flight.

## The scripts

| Script | Verifies |
| --- | --- |
| `verify_engine_loopback` | Worker starts, streams a rendered run, frames come back through the ring buffer |
| `verify_data_roundtrip` | A `Block` written by `writeABR` reads back **through the offline pipeline's field set** — the file-contract guard |
| `verify_legacy_import` | Legacy `ABR_Data` structs (incl. sigProp-style `SIG`) import into the new model |
| `verify_online_advance` | The correlation criterion stops a block early, mid-stream |
| `verify_artifact_rejection` | Voltage/RMS criteria, their prefs, and the make-up runs a rejection triggers |
| `verify_filters` | The display chain has the corners it claims — and never reaches the saved trace |
| `verify_isi_jitter` | Fixed ISI lands on its grid; randomized ISI draws inside its range; the timing channel still marks every onset |
| `verify_live_plot` | Per-stimulus running means, time base, amplitude scaling, control strip |
| `verify_trace_organizer` | Scaling, spacing, selection, marking, `.torg` round-trip, `listenTo` wiring |
| `verify_trace_inspector` | Window-based peak detection, placement, seeding, transfer-on-apply |
| `verify_audio_settings` | Device/channel settings: prefs, a device query that cannot throw, schedule wiring |
| `verify_stimgen_import` | stimgen bank → `StimulusSet`: one variant per entry, regenerated at the DAC rate, declared `informativeParams`, `.spl` round-trip, and an **FFT of every waveform against its own label**. **Skips and passes** without the submodule — a suite must not fail over an optional dependency nobody fetched |
| `verify_stimulation_only` | The no-recording mode: output-only device, `.stimlog`, honest early-stop bookkeeping |
| `verify_timing_selftest` | The pre-run loop-back self-test catches a dead cable without regressing a normal Start |
| `verify_timing_loopback` | Timing pulse recovery: count, jitter, clock drift, detection margin |
| `verify_custom_advance` | Custom criterion loading, validation, and firing |
| `verify_test_runner` | The TestRunner window itself: discovery, ordering, capture, verdicts (bounded nesting — the run it drives is `verify_filters`) |

Each runs standalone.

## The rig diagnostic 🔌

`verify_timing_loopback` doubles as the hardware diagnostic. Against the real device:

```matlab
verify_timing_loopback('Testing',false)          % device/channels from saved audio settings
verify_timing_loopback('Testing',false,'PulseRate',200)  % sweep to find dropped pulses
verify_timing_loopback('Testing',false,'Corrupt',true)   % prove the measurement responds to a known defect
```

It characterizes pulse recovery, latency, jitter, clock drift, and the amplitude margin against the hard-coded 0.1 detection threshold in `find_timing_onsets`. The TestRunner's **Use the rig for the timing loop-back** checkbox runs the same thing.

## Testing mode is not test-only plumbing

Loopback is the GUI's default mode (`mabr.AudioSettings.Testing`; `mabr.acq.Engine(cfg,true)` programmatically): played frames feed back as recorded frames, exercising the full engine, schedule, extraction, artifact, and save paths. `Schedule.TestingFrameDelay` (s/frame) paces loopback for tests needing wall-clock realism; it has no effect on hardware.

## Writing a new verification ✍️

The contract, in full: a function `verify_<thing>()` in `tests/` that **returns on success and throws on failure** (plain `assert` with a message), needs no hardware and no user interaction, cleans up after itself (`onCleanup`; restore any prefs it touches), and prints what it is checking as it goes. Drop it in `tests/` and the TestRunner offers it immediately; add an `@verify_<thing>` call to `run_all_verifications.m` to wire it into the ordered suite.

---

⬅️ [[Extending MABR]] · 🏠 [[Home]]
