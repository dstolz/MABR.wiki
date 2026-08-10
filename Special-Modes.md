# 🧰 Special Modes

> **Track:** 🧑‍🔬 End user · Three ways to run MABR that are not a standard recording: no hardware at all, playback without recording, and rehearsal without saving.

All three live in or beside **Settings ▸ Audio Device (ASIO)…**:

![The audio settings dialog](images/audio-settings.png)

## 🧪 Testing (loopback, no hardware)

**The default out of the box.** No audio device is opened at all — every played frame is fed straight back as the recorded frame, so the *entire* program runs: scheduling, streaming, sweep extraction, artifact rejection, live plots, file writing. This is how you learn the software, rehearse a protocol at your desk, and how the whole [[test suite|Verification Suite]] runs.

Because it decides whether anything else in the dialog matters, the checkbox sits at the top and greys out the device, channel, microphone, and Test Device controls beneath it.

Things to know:

- The "response" in loopback is the stimulus itself — a tone pip far above the 10–3000 Hz ABR display band — so live means look empty until you widen or disable the display filters.
- Calibration is refused in this mode: a loopback would measure the excitation fed back to itself.
- Toggling it rebuilds the acquisition worker (the mode is fixed when the worker starts), which takes a few seconds.

## 📢 Stimulation only (no recording / no loop-back)

For rigs where **another system does the recording** — or none does. Playback and the timing pulse go out exactly as scheduled; **nothing is recorded**. MABR opens an output-only device, so the mode also works on hardware with *no input channels at all*.

What changes, visibly and deliberately:

- The **entire Acquisition panel greys out** and retitles itself `Acquisition — n/a (STIMULATION ONLY)`: no advance criterion (nothing to watch), no artifact threshold (no sweep to judge), no filters (nothing to draw). The Run panel's banner reads `STIMULATION ONLY (no recording)` while a schedule is in flight, and its readouts carry run progress instead of sweep counts.
- No viewers open at Start — two windows that never fill are worse than none.
- The Start-time timing self-test is skipped — there is no input to loop back to.
- **No `.abr` is written.** Instead each run writes a **`.stimlog`**: the complete play-ordered record of what was presented — stimulus, polarity, onset time — which is the only thing that can align MABR's output with the other system's recording. Runs stopped early flag their unreached presentations rather than pretending. See [[Analyzing Your Data]].

Both play channels still go out — the timing pulse is as much an output as the signal, and whatever is recording downstream may well be reading it.

Mutually exclusive with Testing (which opens no device and therefore wins); under stimulation-only the dialog greys just the *input* half — recorder channels and microphone — while device, player channels, and Test Device stay live.

## 👓 Preview (nothing is saved)

Not a dialog setting — the **Preview** button beside Start. A preview is a real acquisition in every respect: blocks are recorded, finalized, judged for artifacts, and pushed to the viewers. The only difference is that nothing reaches disk. Because it is otherwise indistinguishable from a real run, the Run panel's title carries **`PREVIEW (nothing is saved)`** for as long as one is in flight.

Use it to check electrode quality and stimulus audibility on the animal before committing to filenames and folders.

## Which mode when?

| Situation | Mode |
| --- | --- |
| Learning the software, no rig | 🧪 Testing |
| Verifying an install or a code change | 🧪 Testing ([[Verification Suite]]) |
| Rig connected, checking the preparation before data day | 👓 Preview |
| Recording happens in different software / hardware | 📢 Stimulation only |
| Collecting data | none — untick everything, calibrated bank, [[Running an Experiment]] |

---

⬅️ [[Running an Experiment]] · ➡️ [[Troubleshooting]]
