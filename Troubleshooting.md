# 🚑 Troubleshooting

> **Track:** 🧑‍🔬 End user · First step for almost anything: turn up the logger.

```matlab
global GVerbosity
GVerbosity = 3;      % -1 … 3
```

Output also lands in `.error_logs/` under the repository root.

## Startup

**`MABR:windowsOnly`** — MABR is Windows-only.

**`mabr:Config:missingToolboxes`** — the message lists each missing toolbox and minimum version. All five are required, including Parallel Computing. See [[Installation]].

**Start hangs for tens of seconds** — expected on the *first* Start of a session: the parallel pool spins up and the worker handshakes; the status line reports each milestone. Later Starts reuse the warm worker — unless you toggled Testing, which rebuilds it.

**`Undefined function or variable 'mabr…'` on the worker** — the pool predates the MABR path. The engine defends against this automatically; if it still happens, `delete(gcp('nocreate'))` and Start again.

**Design… / Calibration… greyed out** — the stimgen submodule is absent: `git submodule update --init`, restart MATLAB.

## Starting a run

**`mabr:ui:AcqController:timingNotDetected`** — the pre-run self-test streamed timing pulses and none came back. In order of likelihood: the loop-back cable from player timing channel to recorder timing channel is unplugged or broken; the channel maps in **Settings ▸ Audio Device (ASIO)…** don't match the physical patching; the wrong device is selected. This failing *fast* is the feature — fix the cable, not the software. The rig diagnostic (below) characterizes marginal cases.

**`mabr:stim:Schedule:tooLong`** — the run exceeds the ring buffer (~5.8 min at 192 kHz). Reduce repetitions, lengthen nothing (shortening ISI *reduces* duration), or switch to a blocked strategy so each run covers one stimulus. Intermixed strategies render the whole design as one run and hit this first. The check runs before allocation deliberately, so you get this message instead of `MATLAB:nomem`.

**`mabr:stim:Schedule:isi` / `:isiRange`** — the ISI (or the *bottom* of the Random range) is shorter than one sample; or `ISIRange` was given as `[max min]` — it is never silently sorted, because which bound is which is exactly what the mistake is about.

**Red `overlap!` warning** — the longest stimulus doesn't fit inside the ISI (or, with Random, inside the shortest possible draw). Overlapping presentations are **summed**. Lengthen the interval or accept it knowingly.

## Stimulus loading

| Error | Meaning |
| --- | --- |
| `…StimulusSet:noSignal` / `:noID` | Every entry needs a nonempty `signal` and `ID` |
| `…StimulusSet:mixedRates` | All entries must share one sample rate — one run, one clock |
| `…StimulusSet:sampleRate` | The rate must be exactly 192000 Hz |
| `…StimulusSet:timingLength` | An explicit `Timing` channel must match its `signal` in length |
| `…StimulusSet:noStimuli` | The `.mat` holds no struct array with `signal` + `ID` fields |

**Bank label is amber** — not an error: the bank is uncalibrated and its levels are relative. See [[Designing Stimuli]].

## During a run

**Advance dropdown greyed out** — by design: you picked an intermixed strategy. See [[Running an Experiment]].

**Correlation threshold never fires** — it cannot fire before the minimum sweep count (default 32). Watch the live `r =` readout against your threshold; a threshold above what the preparation produces simply means the run plays out in full.

**Live means look empty in Testing mode** — the loopback "response" is a stimulus far above the ABR display band; widen or disable the filters. Not a bug. See [[Special Modes]].

**Everything is rejected as artifact** — the threshold is in **volts at the electrode**: ±100 mV peak / 30 mV RMS defaults suit a typical chain, but a different amplifier gain changes everything. With *every* sweep flagged the mean is blank by design (there is nothing honest to draw). Raise the threshold, or set the criterion to None and judge offline.

**Sweep count stays at zero (real hardware)** — sweeps are cut from the recorded **timing channel**. Confirm the loop-back cable and the recorder `[signal timing]` mapping; run the rig diagnostic:

```matlab
verify_timing_loopback('Testing',false)
```

It reports pulse recovery, latency, jitter, clock drift, and how much amplitude margin the pulses have over the detection threshold — and a `'PulseRate'` sweep finds where a device starts dropping pulses.

## Files and analysis

**`mabr:data:io:noABRData`** — the file holds no `ABR_Data` struct. `.abr` files are MAT-files: `load(file,'-mat')`.

**`batchABRAnalysis` errors on argument counts** — known, deliberate; call the pipeline functions directly with name-value syntax. See [[Analyzing Your Data]].

**Filtering "not applied" when reading files in code** — `Recording` filtering is opt-in: assign `Filters` and call `designFilters()`; until then everything reads raw. The saved file is always raw regardless.

## The device

**Calibration can't open the device / first calibration after acquiring fails** — should not happen: MABR asks the idle worker to release the device automatically. If a third-party program is fighting for the ASIO device, close it; an ASIO device has exactly one owner.

**Test Device reports a rate ≠ 192000** — the driver is not granting MABR's fixed DAC rate; fix it in the device's own control panel. Every stimulus is rendered at 192 kHz and nothing in MABR will resample to accommodate a driver.

## Clean slate 🧹

```matlab
% close MABR, then:
delete(gcp('nocreate'))          % drop the worker pool
```

Delete `.runtime_data/` (ring-buffer files; recreated on next launch) and relaunch with `MABR`. Preferences (device, thresholds, window positions) live in MATLAB prefs group `MABR` — `rmpref('MABR')` resets every remembered setting to defaults.

---

Still stuck? Run the [[Verification Suite]] — it isolates whether the problem is the install, the rig, or the protocol.
