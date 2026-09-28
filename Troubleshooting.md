# 🚑 Troubleshooting

> **Track:** 🧑‍🔬 End user · First step for almost anything: turn up the logger, and read the day's log.

```matlab
global GVerbosity
GVerbosity = 2;      % command window: 0 quiet … 4 per-iteration trace
```

Levels 3 and above print a lot and can perturb acquisition timing; use them for diagnosis, not for real recordings.

The command window and the log file are gated **separately**. `GVerbosity` decides what you see; `GLogVerbosity` (default `Inf`, everything) decides what goes into the daily file. Turning the console quiet therefore does not throw away the detail that explains a failure. The file is `.error_logs/error_log_<ddmmmyyyy>.txt` under the repository root, and is the right thing to attach to a bug report:

```matlab
mabr.log.logFile          % the path of today's log
```

If the MABR folder sits on a read-only or synced share, move the logs with `granary.setLogDir('D:\rig_logs')`. The choice is remembered.

## Startup

**`MABR:windowsOnly`** — MABR is Windows-only.

**`mabr:Config:missingToolboxes`** — the message lists each missing toolbox and minimum version. All five are required, including Parallel Computing. See [[Installation]].

**`The granary logging package is not on the MATLAB path`** — the `external/granary` submodule was never fetched. MABR still runs and still prints to the command window, but writes **no log file**. Run `git submodule update --init` in the MABR folder and restart MATLAB.

**Start hangs for tens of seconds** — expected on the *first* Start of a session: the parallel pool spins up and the acquisition and compute workers handshake; the status line reports each milestone. Later Starts reuse the warm workers, unless you changed Test Mode, the sample rate, or **Background compute workers**, each of which rebuilds them. With **Shut down parallel pool on exit** ticked (the default), every launch of MABR starts a fresh pool; untick it to keep the pool warm between launches.

**`The parallel pool could not be sized for the compute workers; computing in this window for the session.`** — the pool was busy, or your cluster profile allows fewer than three workers. Acquisition is unaffected; the live processing just runs in the main window, which can lower the live plot's frame rate with several windows open. Raise the profile's worker count, or untick **Settings ▸ Background compute workers**. See [[Compute Workers]].

**`Timed out waiting for the acquisition worker handshake`** — the background worker did not start. Test with `parpool('Processes',1)` and fix whatever that reports. If a pool was already running from before MABR was on the path, `delete(gcp('nocreate'))` and Start again. Another MATLAB holding the pool or the audio device will also do it; close it.

**`Undefined function or variable 'mabr…'` on the worker** — the pool predates the MABR path. The engine defends against this automatically; if it still happens, `delete(gcp('nocreate'))` and Start again.

**Design… / Calibration… greyed out** — the stimgen submodule is absent: `git submodule update --init`, restart MATLAB.

**MABR opened on somebody else's subject and bank** — **Restore settings from last session** is on (the default), so MABR reopened with what the last session ended with; the status line says `Settings restored from the last session.` Untick it under **Settings** on a shared rig, or keep a named configuration per protocol (**File ▸ Save Configuration…**).

## Starting a run

**`mabr:ui:AcqController:timingNotDetected`** — the pre-run self-test streamed timing pulses and none came back. In order of likelihood: the loop-back cable from player timing channel to recorder timing channel is unplugged or broken; the channel maps in **Settings ▸ Audio Device (ASIO)…** don't match the physical patching; the wrong device is selected; the loop-back pulse is attenuated below the detection threshold. This failing *fast* is the feature: fix the cable, not the software. To confirm the software side is fine, tick **Test Mode** and run; if that works, the problem is in the wiring. The rig diagnostic (below) characterizes marginal cases.

**`mabr:stim:Schedule:tooLong`** — the run exceeds the ring buffer (~5.8 min at 192 kHz). Reduce repetitions, shorten the ISI, or switch to a blocked strategy so each run covers one stimulus. Intermixed strategies render the whole design as one run and hit this first. The check runs before anything is built, so you get this message instead of `MATLAB:nomem`.

**`mabr:stim:Schedule:sampleRate`** (bank label red) — the bank was rendered at one rate and the device is set to another. This happens when the sample rate is changed under a bank MABR could not regenerate (a bank built in the designer and never saved, or a `.mat` of pre-rendered waveforms). Reload or rebuild the bank at the new rate, or set the device back in **Settings ▸ Audio Device (ASIO)…**.

**`mabr:stim:Schedule:isi` / `:isiRange`** — the ISI (or the *bottom* of the Random range) is shorter than one sample; or the range was given as `[max min]`. It is never silently sorted, because which bound is which is exactly what the mistake is about.

**`mabr:stim:Schedule:noStrategyFcn` / `:strategyFcn`** — the strategy is `custom` but no function is set, or your custom strategy function threw an error (the message names it). MABR refuses rather than falling back to a built-in order, because a session presented in an order nobody chose is worse than one that will not start. Fix the function, or pick it again from **Custom function…**. See [[Extending MABR]].

**Red `overlap!` warning** — the longest stimulus doesn't fit inside the ISI (or, with Random, inside the shortest possible draw). Overlapping presentations are **summed**. Lengthen the interval or accept it knowingly.

## Stimulus loading

| Error | Meaning |
| --- | --- |
| `…StimulusSet:noSignal` / `:noID` | Every entry needs a nonempty `signal` and `ID` |
| `…StimulusSet:mixedRates` | All entries must share one sample rate: one run, one clock |
| `…StimulusSet:sampleRate` | The bank's rate must equal the device sample rate set in the audio settings (192 kHz by default) |
| `…StimulusSet:timingLength` | An explicit `Timing` channel must match its `signal` in length |
| `…StimulusSet:noStimuli` | The `.mat` holds no struct array with `signal` + `ID` fields |
| `…fromStimgen:calibrationRate` | The bank's stimgen **filter** calibration was measured at a different sample rate. Recalibrate through **Settings ▸ Calibration…** (which measures at the device rate), or redesign the filter at that rate |

**Bank label is amber** — not an error: the bank is uncalibrated and its levels are relative. See [[Designing Stimuli]].

## During a run

**`Alignment: MISALIGNED: …` on the status line** — the timing pulses that came back do not line up with the presentations that were planned, so the sweeps of that run cannot be trusted to belong to the conditions they are labelled with. The message says how badly (jitter in samples, spurious pulses, or, in Test Mode, which presentation's samples are the wrong stimulus). A large constant offset with no jitter is only latency and is *not* flagged. On a rig, suspect the loop-back wiring, a sample rate that differs between MABR and the ASIO panel, or dropped frames (look for `# Underruns` in the log). Run `verify_timing_loopback('Testing',false)` to characterize the loop-back, and `verify_test_mode` to confirm MABR's own chain with the rig taken out. See [[Test Mode]].

**My data look like a perfect stimulus** — the session ran in [[Test Mode]], which copies the stimulus into the acquisition buffer. Check `ABR_Data.TestMode` in the file. Turn it off in **Settings ▸ Audio Device (ASIO)…**.

**Advance dropdown greyed out** — by design: you picked an intermixed strategy (or a custom one that intermixes). See [[Running an Experiment]]. Under stimulation only the whole Acquisition panel is greyed; see [[Special Modes]].

**Correlation threshold never fires** — it cannot fire before the minimum sweep count (default 32). Watch the Run panel's `r =` readout against your threshold; a threshold above what the preparation produces simply means the run plays out in full. Press **Advance** to move on.

**Live means look empty in Test Mode** — the "response" is a stimulus well above the ABR display band; widen or disable the filters. Not a bug. See [[Special Modes]].

**Everything is rejected as artifact** — the thresholds are in **volts at the electrodes**, which MABR can only work out if it knows your amplifier's gain. Set **Amplifier gain** in **Settings ▸ Audio Device (ASIO)…** (linear V/V, e.g. `10000`, not dB). With the gain right, the ±100 mV peak / 30 mV RMS defaults are generous. With *every* sweep flagged the mean is blank by design (there is nothing honest to draw). Raise the threshold, or set the criterion to None and judge offline.

**Amplitudes are off by a round factor** — the amplifier gain is wrong, or entered in dB. Every `.abr` records the gain it was divided by as `ADC.AmplifierGain`, so a file saved with the wrong value can be corrected offline.

**Sweep count stays at zero (real hardware)** — sweeps are cut from the recorded **timing channel**. Confirm the loop-back cable and the recorder `[signal timing]` mapping; run the rig diagnostic:

```matlab
verify_timing_loopback('Testing',false)
```

It reports pulse recovery, latency, jitter, clock drift, and how much amplitude margin the pulses have over the detection threshold. A `'PulseRate'` sweep finds where a device starts dropping pulses.

**The live plot is flat, or noise only** — if the latest sweep is flat, no signal is arriving: check electrodes and the amplifier. If it is noisy but the mean never converges, the response may genuinely be absent (below threshold), or the sweeps are misaligned; watch for a `MISALIGNED` report.

**Underruns or overruns in the command window** — the worker could not keep up with the audio stream. Close other applications, especially heavy disk or network work. Occasional underruns at the start of a block are usually harmless; continuous ones mean the data are not trustworthy.

**The live plot gets sluggish with the progress and analysis windows open** — tick **Settings ▸ Background compute workers** (takes effect at the next Start). If it is already ticked, check the status line for a note that the pool could not hold the workers, or that a compute worker stalled and was written off for the session; the log has the details. See [[Compute Workers]].

**An analysis window stopped updating after I picked a custom metric** — a custom metric function hung the metrics worker. MABR relaunches the worker once, drops the custom metrics, and flags the window; pick another metric to resume. See [[Online Analysis]].

## Files and analysis

**No files appear in the output folder** — the **Output** field is empty or unwritable, or you pressed **Preview**, which writes nothing. Under stimulation only, look for `.stimlog` files rather than `.abr`.

**`mabr:data:io:noABRData`** — the file holds no `ABR_Data` struct. `.abr` files are MAT-files: `load(file,'-mat')`.

**Offline analysis finds no files or wrong parameters** — filenames are parsed to recover stimulus parameters. Renaming files breaks this. See [[Data Model and File Formats]].

**`batchABRAnalysis` errors on argument counts** — known, deliberate; call the pipeline functions directly with name-value syntax, or use the [[Offline Analysis Classes]]. See [[Analyzing Your Data]].

**Filtering "not applied" when reading files in code** — `Recording` filtering is opt-in: assign `Filters` and call `designFilters()`; until then everything reads raw. The saved file is always raw regardless.

**I closed the window mid-recording** — closing shuts down the workers and releases the device. The condition in progress is lost; every condition completed before it is already saved. Use **Abort** instead, which saves the current condition first. Your notes are safe either way in the `.notes` journal.

## The device

**Calibration can't open the device / first calibration after acquiring fails** — should not happen: MABR asks the idle worker to release the device automatically. If a third-party program is fighting for the ASIO device, close it; an ASIO device has exactly one owner.

**Test Device reports a rate other than the one selected** — most ASIO drivers set the rate in their own control panel and MATLAB follows it. Press **ASIO panel…** beside the sample rate, set the rate there, and press **Test Device** again until the two agree. Alternatively, set MABR's **Sample rate** to what the device grants. MABR never resamples to accommodate a driver: stimuli are rendered at the selected rate, and a device running at another would play them at the wrong speed.

## Clean slate 🧹

```matlab
% close MABR, then:
delete(gcp('nocreate'))          % drop the worker pool (if it was kept)
```

Delete `.runtime_data/` (ring-buffer and compute-worker files, recreated on next launch) and relaunch with `MABR`. Preferences (device, rate, gain, thresholds, window positions, which windows open, the last session's settings) live in MATLAB prefs group `MABR`; `rmpref('MABR')` resets every remembered setting to its default. To just open once without the last session's settings, untick **Settings ▸ Restore settings from last session** and relaunch.

---

Still stuck? Run the [[Verification Suite]]. It isolates whether the problem is the install, the rig, or the protocol.
