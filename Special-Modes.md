# 🧰 Special Modes

> **Track:** 🧑‍🔬 End user · Three ways to run MABR that are not a standard recording: no hardware at all, playback without recording, and rehearsal without saving.

The first two are checkboxes at the top of **Settings ▸ Audio Device (ASIO)…**; the third is the **Preview** button beside Start.

![The audio settings dialog](images/audio-settings.png)

## 🔁 Test Mode (no hardware)

**The default out of the box.** No audio device is opened. Every frame of the stimulus is copied straight into the acquisition buffer, signal and timing channel both, so the *entire* program runs: scheduling, streaming, sweep extraction, artifact rejection, live plots, analysis windows, file writing. This is how you learn the software, rehearse a protocol at your desk, and how the whole [[test suite|Verification Suite]] runs.

It is also a **check**. Because each sweep that comes back is exactly the presentation the plan put at that onset, MABR can confirm after every run that the plan, the timing channel and the sweep attribution agree, and says so on the status line. That is the subject of its own page: **[[Test Mode]]**.

Things to know:

- The checkbox sits at the top of the dialog because it decides whether anything below it matters. It greys out the device, channel, microphone, amplifier gain, ASIO panel… and Test Device controls. The **sample rate** stays live: stimuli are rendered at it with or without a device.
- The files it writes **are not data**. They hold the stimulus. The Run panel reads `Run — TEST MODE (recording the stimulus, not a subject)` during a run, and every `.abr` carries `ABR_Data.TestMode = true`.
- The "response" is the stimulus itself, a tone pip well above the 10–3000 Hz ABR display band, so live means can look small or empty until you widen or disable the display filters.
- Calibration is refused in this mode: it would measure the excitation copied back to itself.
- Changing it rebuilds the acquisition worker at the next Start (the mode is fixed when the worker starts), which takes a few seconds.

## 📢 Stimulation only (no recording / no loop-back)

For rigs where **another system does the recording**, or none does. Playback and the timing pulse go out exactly as scheduled; **nothing is recorded**. MABR opens an output-only device, so the mode also works on hardware with *no input channels at all*, and it needs no loop-back cable.

What changes, visibly and deliberately:

![The main window under stimulation only](images/main-window-stimulation-only.png)

- The **entire Acquisition panel greys out** and retitles itself `Acquisition — n/a (STIMULATION ONLY)`: no advance criterion (nothing to watch), no artifact threshold (no sweep to judge), no filters (`n/a — nothing is recorded`). The panel greys the moment you press **Commit** in the audio dialog, so you see the consequence while you can still undo it.
- The toolbar's live plot and online analysis buttons grey out too; there is nothing for them to show.
- At Start, only the **Progress Monitor** opens, whatever **Windows to open at Start** says. It is the one window that fills, since the plan still walks itself run by run. See [[Online Analysis]].
- The Run panel's banner reads `Run — STIMULATION ONLY (no recording)` while a schedule is in flight, and its readouts show run progress (`Run k/N`, `no recording`) instead of sweep counts.
- The Start-time timing self-test is skipped: there is no input to loop back to.
- **No `.abr` is written.** Instead each run writes a **`.stimlog`** to the output folder: the complete play-ordered record of what was presented (stimulus, polarity, onset time), the bank's parameters, the schedule settings, and the session notes. It is the only thing that can align MABR's output with the other system's recording. A run stopped early lists its whole plan with the unreached presentations flagged `Presented = false`, rather than a truncated or invented one. At the end the status line says how many logs were written and where. See [[Analyzing Your Data]].

Both play channels still go out. The timing pulse is as much an output as the signal, and whatever is recording downstream may well be reading it.

In the dialog, stimulation only greys just the *input* half (recorder channels, microphone, amplifier gain), while device, player channels, sample rate and Test Device stay live. It is mutually exclusive with Test Mode, which opens no device and therefore wins: the stimulation-only checkbox is greyed while Test Mode is ticked.

## 👓 Preview (nothing is saved)

Not a dialog setting: the **Preview** button beside Start. A preview is a real acquisition in every respect. Blocks are recorded, finalized, judged for artifacts, checked for alignment, and pushed to the viewers. The only difference is that nothing reaches disk: no `.abr`, no `.stimlog`, no notes journal, and the output folder is not added to the remembered list. Because a preview is otherwise indistinguishable from a real run, the Run panel's title carries **`Run — PREVIEW (nothing is saved)`** for as long as one is in flight. (A Test Mode or stimulation-only banner takes precedence over it.)

Use it to check electrode quality and stimulus audibility on the animal before committing to filenames and folders. Notes you write during a preview are kept, and reach the files of the next real run.

## Which mode when?

| Situation | Mode |
| --- | --- |
| Learning the software, no rig | 🔁 Test Mode |
| Verifying an install or a code change | 🔁 Test Mode ([[Verification Suite]]) |
| Checking that sweeps are filed under the right conditions | 🔁 [[Test Mode]] |
| Rig connected, checking the preparation before data day | 👓 Preview |
| Recording happens in different software / hardware | 📢 Stimulation only |
| Collecting data | none: untick both boxes, calibrated bank, [[Running an Experiment]] |

---

⬅️ [[Running an Experiment]] · ➡️ [[Test Mode]]
