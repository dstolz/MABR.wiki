# 🔁 Test Mode

> **Track:** 🧑‍🔬 End user · What Test Mode does, what it proves, and why the files it writes are not data. This is the page **Help ▸ About Test Mode…** and the link in the audio settings dialog open.

**Test Mode copies the stimulus straight into the acquisition buffer.** No audio device is opened. Every frame MABR would have played is written into the acquisition ring buffer instead, both the signal channel and the timing channel, so the samples "recorded" at each onset *are* the samples the schedule put there.

That makes it a check, not only a way to run MABR without hardware. It answers the question every other number in a session depends on:

> Is the stimulus a file is labelled with the stimulus that actually produced its sweeps?

Turn it on in **Settings ▸ Audio Device (ASIO)…** with the checkbox at the top of the dialog, **Test Mode — copy the stimulus into the acquisition buffer**. It is **on by default** on a fresh install, so a new user can run the whole program at a desk. The **What Test Mode proves** link beside the checkbox opens this page.

![The audio settings dialog with Test Mode on: the device controls greyed](images/audio-settings-testmode.png)

---

## 🤔 Why the question needs answering

A sweep is not stored with its stimulus attached. MABR stores a continuous trace and a list of onsets, and matches stimulus metadata to sweeps **by position**: the k-th recovered onset is paired with the k-th planned presentation. That pairing passes through several stages:

- the **plan** decides which stimulus is presented when,
- the **render** turns the plan into waveforms and one timing pulse per presentation,
- the **acquisition worker** streams it frame by frame,
- the **ring buffer** stores what comes back,
- **onset recovery** finds the timing pulses again,
- **finalization** splits the trace by stimulus and writes one `.abr` per condition.

If any one of those slips by a single presentation, nothing crashes and nothing looks wrong. You get a full set of files with plausible averages in which every sweep is filed under the wrong condition. A threshold series built from them is wrong in a way no amount of looking at the traces will show.

Test Mode takes the rig out of the chain, so the rest of it can be checked against a known answer.

---

## ✅ What a Test Mode run tells you

After **every run** in Test Mode, MABR puts a verdict on the status line:

```text
Test Mode — 48/48 presentations aligned (offset 0 samples); every presentation
matches its own waveform (max error 4.1e-06)
```

That line makes two separate claims.

### 1. The onsets are where the plan put them

Every timing pulse recovered from the recording is compared with the onset list the plan rendered. The report carries:

| Field | Meaning |
| --- | --- |
| `NumExpected` / `NumRecovered` | Presentations planned, and timing pulses found |
| `Offset` | The constant lag between plan and recording, in samples. **0** in Test Mode, because no device is in the path |
| `Jitter` | The largest departure from that constant offset. **This is the number that matters.** A constant offset is a cable; a varying one means the k-th sweep is not the k-th presentation |
| `Extra` | Pulses recovered beyond the plan. A spurious pulse shifts the pairing for every sweep after it |
| `Truncated` | Fewer pulses came back than were planned. Not a fault by itself: a run stopped early by **Abort**, **Advance** or an advance criterion plays fewer presentations than it rendered |
| `Aligned` | Zero jitter, no spurious pulses, and at least one presentation recovered |

### 2. The samples at each onset are the right stimulus

Only Test Mode can answer this half, and it is the reason the mode exists. MABR reads the recorded samples at each recovered onset and compares them, sample for sample, with the waveform the schedule assigned to that presentation, **multiplied by the polarity it assigned**. `max error` is the worst disagreement across the whole run.

This catches faults the onset arithmetic cannot see: waveforms rendered in one order and labelled in another, or a polarity applied to the wrong presentation. Both leave every onset exactly where it belongs.

On a real rig the waveform comparison is skipped rather than failed, because what comes back through a converter is not the waveform that went out. The onset half still runs after every recorded run. On a rig a clean result goes only to the log, since the same line after every run would be noise the eye stops reading. A misalignment is always put on the status line as `Alignment: MISALIGNED: …` and logged in red, whatever mode produced it.

**The tolerance differs by mode, and nowhere else:**

| Mode | Allowed jitter | Why |
| --- | --- | --- |
| Test Mode | **0 samples** | Nothing is being measured, so one sample of drift is a defect |
| Real rig | **50 µs** | The same limit the rig diagnostic `verify_timing_loopback` uses, so MABR and its own diagnostic cannot disagree about whether a rig is healthy |

The rig limit is deliberately not tighter. A red warning that fires on every ordinary run is one you learn to ignore, and then you ignore it on the run that really is misaligned too.

### What "aligned" is worth

A clean Test Mode run means the schedule, the render, the timing channel, the ring buffer, onset recovery and sweep attribution all agree with each other. It says **nothing** about your electrodes, amplifier, speaker or subject, since no signal ever left the computer. What it establishes is that when real signal does arrive, MABR will file it under the right condition.

---

## 🔢 Reading the numbers

**`max error ~1e-06`** is the expected result. MABR adds about one part in a million of dither to the copied signal, far below any converter's noise floor. Without it every sweep of a condition would be identical: the standard deviation would be exactly zero and the correlation exactly one, and the live view's error bands and the correlation early-stop could not be exercised in the one mode built for exercising them.

**`offset 0`** is expected and required. A non-zero offset in Test Mode is a defect, not latency. Nothing is in the path to be late.

**`MISALIGNED`** on the status line, or in red in the log, means the run's sweeps cannot be trusted to belong to the conditions they are labelled with. Do not go on to a real session until it is resolved. See [[Troubleshooting]].

---

## ⚠️ The files it writes are not data

In every other respect a Test Mode run is a **full** acquisition. It finalizes blocks, computes metrics, feeds the live plot, the analysis windows and the trace organizer, and writes ordinary `.abr` files into the output folder. Those files hold the stimulus, not a recording of a subject.

MABR makes this as hard to miss as it can:

- the Run panel is titled **`Run — TEST MODE (recording the stimulus, not a subject)`** for as long as a run is in flight. This banner outranks both `PREVIEW` and `STIMULATION ONLY`;
- the one-line summary of the audio settings (the status line after you commit them, and the tooltip in the dialog) begins `TEST MODE (stimulus copied to acquisition)`;
- every `.abr` carries **`ABR_Data.TestMode`** at the top level of the struct. The field is always present and is `false` for an ordinary run. A field that appeared only sometimes would leave offline code guessing, and guessing that a missing field means "real data" would be the wrong way round.

To check a file you already have:

```matlab
>> D = load('SUBJ_ID_001_Frequency_8kHz_Level_30dB_260828T101500.abr','-mat');
>> D.ABR_Data.TestMode
ans =
  logical
   1
```

The offline analysis classes warn when they load a file that carries the flag. See [[Offline Analysis Classes]].

If you want the check without the files, press **Preview** instead of **Start**. It runs everything and writes nothing.

---

## 🚫 What Test Mode is not

- **Not a substitute for the timing loop-back self-test.** That check runs at the start of every real session and catches a broken or mis-mapped loop-back cable. Test Mode cannot see that kind of rig problem, because no cable is in its path.
- **Not a rig diagnostic.** For that, run `verify_timing_loopback('Testing',false)` and `verify_stimulus_alignment('Testing',false)`. They stream through the real device and report latency, jitter and clock drift. See [[Verification Suite]].
- **Not usable for calibration.** **Settings ▸ Calibration…** refuses to run in Test Mode, because the "measurement" would be the excitation signal copied back into the acquisition buffer.
- **Not compatible with Stimulation only.** The two are mutually exclusive and Test Mode wins. It opens no device at all, so there is nothing for stimulation only to be a mode of. The dialog greys the stimulation-only checkbox while Test Mode is ticked.

Two settings still matter under Test Mode. The **Sample rate** stays live, because stimuli are rendered at it and the ring buffer is filled at it whether or not a device is opened. The **Amplifier gain** is ignored, because no amplifier is in the path. See [[Special Modes]] for how Test Mode compares with the other modes.

---

## 💻 The same check from the command line

All of the above is one verification script, which the GUI also offers under **Help ▸ Verification Tests…**:

```matlab
>> verify_test_mode
```

It checks the copy itself (ring buffer against the rendered stimulus, timing channel bit for bit), the report MABR draws from it, the mark on the blocks and files, and that the check can actually **fail**, by re-running it over deliberately corrupted onsets. A check that cannot fail is not a check.

For the same correspondence taken apart stage by stage, including through the compute workers, run `verify_stimulus_alignment`. See [[Verification Suite]].

---

## 🛠️ Where this lives in the code

| Piece | Where |
| --- | --- |
| The copy itself | [`mabr.acq.worker_loop`](https://github.com/dstolz/MABR/blob/master/+mabr/+acq/worker_loop.m), the Test Mode branch of `stream_block` |
| The setting | [`mabr.AudioSettings.Testing`](https://github.com/dstolz/MABR/blob/master/+mabr/AudioSettings.m) |
| The dialog | [`mabr.ui.AudioSettingsDialog`](https://github.com/dstolz/MABR/blob/master/+mabr/+ui/AudioSettingsDialog.m) |
| The onset arithmetic | [`mabr.metrics.alignment_report`](https://github.com/dstolz/MABR/blob/master/+mabr/+metrics/alignment_report.m) |
| The verdict | [`mabr.ui.AcqController.alignmentCheck`](https://github.com/dstolz/MABR/blob/master/+mabr/+ui/AcqController.m), raised as the `AlignmentChecked` event |
| The mark on a file | [`mabr.data.io.writeABR`](https://github.com/dstolz/MABR/blob/master/+mabr/+data/io.m) → `ABR_Data.TestMode` |
| The test | [`tests/verify_test_mode.m`](https://github.com/dstolz/MABR/blob/master/tests/verify_test_mode.m) |

Internally the property is still called `Testing`. That is the name MATLAB prefs and every `.mabrcfg` ever saved use, and renaming a stored field to improve a label would cost every one of those files its setting.

---

⬅️ [[Special Modes]] · ➡️ [[Troubleshooting]]
