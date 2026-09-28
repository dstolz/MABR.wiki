# 🎓 Tutorial: Your First Session

> **Track:** 🧑‍🔬 End user · A complete walkthrough from launch to saved data. Works on any machine that passes [[Installation]] — **no hardware needed** until the last section.

MABR ships in **[[Test Mode]]** by default: no audio device is opened, and every frame of the stimulus is copied straight into the acquisition buffer as if it were the recorded response. The entire program (scheduling, streaming, live plots, artifact rejection, file writing) runs exactly as it would on a rig, so this tutorial is safe to follow at your desk. As a bonus, every run ends with a check that each sweep landed exactly where the plan put it.

## The short version

1. `>> MABR` in MATLAB.
2. Type a subject ID and pick an output folder.
3. Click **Demo** to load the built-in tone-pip bank.
4. Press **Start** and watch the live plot. The status line confirms each run is aligned.
5. Open the finished traces in the Trace Organizer, double-click one, and measure waves I–V.

Each condition is saved to its own `.abr` file **as soon as it finishes** — if anything goes wrong mid-session, everything recorded up to that point is already on disk.

---

## Step 1 — Launch 🚀

```matlab
>> MABR
```

The main window opens. It has five panels, worked top to bottom: **Session** (who and where), **Stimulus** (what to play), **Presentation** (how to order it), **Acquisition** (when to stop, what to reject), and **Run** (the transport). Above them, a toolbar opens every other window: the live plot, the online analysis, the trace organizer, the stimulus viewer, the progress monitor, and the session notes.

![The MABR main window](images/main-window.png)

The first launch may also show a toolbox warning if something from [[Installation]] is missing. Fix that first.

On later launches MABR reopens with the settings your last session ended with (subject, output folder, bank, repetitions, strategy, timing, and so on), and the status line says `Settings restored from the last session.` Switch that off under **Settings ▸ Restore settings from last session** if a shared rig should always start clean.

## Step 2 — Say who and where 📁

- **Subject ID** — free text; it becomes the first part of every filename. `Rat42` becomes `SUBJ_ID_42`. The ten most recent IDs are remembered across sessions.
- **Output** — the folder `.abr` files land in; **Browse…** opens a picker, and the folder is created if it doesn't exist. A folder per subject or session is a good habit — the offline analysis tools treat each folder as one session.

> 💡 Leaving **Output** empty records without saving — blocks stay in memory for the viewers only. Useful for a dry run; not for data day.

## Step 3 — Load a stimulus bank 🔊

MABR does not create sounds — it plays waveforms a stimulus package produced, so that the levels in your data mean what they say. The Stimulus panel offers three routes:

- **Design…** — the stimgen bank editor, the suggested route for real experiments. See [[Designing Stimuli]].
- **Load bank…** — a saved stimgen `.spl`, or a `.mat` of pre-computed stimuli.
- **Demo** — a built-in grid of tone pips (8 and 16 kHz × 30 and 60 dB). **Uncalibrated; for learning and testing only.**

For this tutorial, click **Demo**. The bank label switches from a red `(none loaded)` to `4 stimuli · demo` — in **amber**, because the demo bank carries no calibration. (Amber is a warning you will care about later: see the Calibration section of [[Designing Stimuli]].)

Curious what you just loaded? The loudspeaker toolbar button opens the **Stimulus Viewer** — each entry's waveform and spectrum, with overlaid entries sharing one 0 dB reference so level differences stay visible:

![The Stimulus Viewer](images/stimulus-viewer.png)

## Step 4 — Choose the presentation 🎛️

The Presentation panel decides *how* the four stimuli are played. The defaults are fine for a first run, but look at each control:

- **Strategy** — `Blocked` plays all repetitions of one stimulus, then the next. The interleaved/shuffled options intermix conditions within one continuous run; MABR still saves one file per condition. **Custom function…** lets your own function decide the order. See [[Running an Experiment]].
- **Repetitions** — how many sweeps per stimulus (the demo bank starts at 256). **Per stimulus…** opens a small editor with a live total and duration estimate.
- **ISI / Rate** — onset-to-onset spacing; the two fields are one number seen two ways. Default 21.1 Hz. **Random** switches to an interval drawn per presentation from a `[min max]` range.
- **Plan summary** — the grey line reports runs × presentations and an estimated duration. It is computed by the same code Start uses, so what you preview is what you run.

## Step 5 — Decide when a condition stops 🎯

In the Acquisition panel:

- **All Repetitions** — play everything you asked for. Predictable.
- **Correlation Threshold** — stop early once the response becomes statistically reproducible (the Run panel's live `r =` value reaching your threshold, default 0.5). Strong conditions finish in a fraction of the sweeps weak ones need, which can meaningfully shorten a session. Blocked strategies only.
- **Custom…** — your own stopping rule, picked from a file. See [[Extending MABR]].

Leave the artifact criterion and filters at their defaults for now — they are explained in [[Running an Experiment]]. One thing worth knowing already: **saved files always hold the raw trace**; filters only change what you *see*.

## Step 6 — Start ▶️

Press **Start**.

The first start of a session is slow (**tens of seconds**) while the parallel pool spins up and the acquisition and compute workers handshake. The status line reports each milestone. Later starts reuse the warm workers and are quick.

Then, for each condition: the status lamp walks `PrepBlock → Acquire → BlockComplete → AdvanceBlock`, sweeps accumulate, and when your stop criterion fires the condition is finalized, written to disk, and the next one begins. The status line names each file as it is saved. While the run is in flight, the Run panel's title reads **`Run — TEST MODE (recording the stimulus, not a subject)`**, a reminder that these files are not data.

After every run, Test Mode reports whether the sweeps landed where the plan put them:

```text
Test Mode — 256/256 presentations aligned (offset 0 samples); every presentation matches its own waveform (max error 4.1e-06)
```

That is what you want to see. `MISALIGNED` means the sweeps cannot be trusted to belong to their conditions. See [[Test Mode]].

The **Live Plot** and the **Trace Organizer** opened beside the main window at Start. Those two are the default; choose which windows open by themselves under **Settings ▸ Windows to open at Start**. The Live Plot is where you watch it happen:

![The Live Plot, a Frequency × Level grid](images/live-plot.png)

- **Top axes** — the most recent single sweep, on its own scale (a raw sweep is tens of times the size of an average). The scale moves in steps, so you can see whether this sweep is bigger than the last. Railing, flat, or 60 Hz-dominated? Something is wrong at the electrodes. It turns **red** when a sweep is rejected as artifact.
- **Below** — one **running mean per stimulus** in the current run: the ABR emerging from the noise. Conditions are named by the parameters the bank varies (`8 kHz, 30 dB`).
- **The strip along the bottom** — **Means:** lays the means out Overlaid, Separate, as a **Grid** (frequency across, level up), or **Stacked** into the offset level series a threshold is read from. **Group:** picks the parameter that colours and arranges them. Then the time window, the amplitude scaling, and **Analysis…**, which opens an online analysis window.
- **Right-click the means** for an error band: ± 1 SD, ± 1 SEM, or a 90/95/99% confidence interval.

![The Live Plot, stacked, with SEM bands](images/live-plot-stacked.png)

Details: [[Viewing Your Data]].

> 🔁 **Test Mode note:** the "response" is the stimulus itself, a tone pip well above the 10–3000 Hz display band, so the means can look small or empty until you open **Filters…** and widen or disable the chain. This is the display filter doing its job, not a bug.

Two more windows are worth a look while the schedule runs, both one toolbar press away:

- the **Progress Monitor** (three part-filled bars): how far the schedule has got and how long is left. Its default view is a compact header; it can also show a bar per condition or a Frequency × Level heat map.
- the **online analysis** window (three rising points on axes): one metric, such as RMS amplitude or peak latency, plotted against the stimulus parameters and refreshed as the schedule runs. Each press opens another window.

Both are described in [[Online Analysis]].

![The Progress Monitor](images/progress-monitor.png)

Something happened at the bench? Press the **notepad** toolbar button, type a line such as `ear plug slipped`, and press Enter. Each note is stamped with the time and, during a run, the run and sweep count it was written at (`[R02 S0128 09:17:05] ear plug slipped`). The whole notebook is saved into every file the session writes.

While it runs: **Pause** suspends in place, **Advance** ends the current run early *and saves it*, **Abort** ends the schedule *and saves the current run*. Nothing is ever discarded by any transport button.

## Step 7 — Look at what you recorded 📈

The **Trace Organizer** collected a stacked trace for each finished condition as it landed:

![The Trace Organizer with a level series](images/trace-organizer.png)

- Click to select; drag vertically to reorder the stack.
- `Up`/`Down` scale amplitude; `Shift+Up`/`Shift+Down` change spacing; `F1` lists every shortcut.
- **Ctrl+S** saves the arranged view to a `.torg` file that reloads exactly as you left it.

**Double-click a trace** to open it in the **Trace Inspector** and put numbers on it:

![The Trace Inspector measuring waves I–V](images/trace-inspector.png)

Waves I–V are auto-detected inside their search windows the moment the window opens — drag any marker the detection got wrong, or click on the trace with a wave row selected to place it (it snaps to the nearest peak). The table shows each wave's latency and amplitude plus the interpeak intervals; **Copy table** puts them on the clipboard, and **Apply & Close** writes the markers back onto the organizer's trace, where they are saved with the view.

## Step 8 — Find your files 💾

In your output folder, one file per condition:

```text
SUBJ_ID_001_Frequency_8kHz_Level_30dB_260810T141530.abr
SUBJ_ID_001_Frequency_8kHz_Level_60dB_260810T141812.abr
...
```

The names are not cosmetic: the offline tools parse the stimulus parameters back out of them. `.abr` files are MAT-files; `load(file,'-mat')` gives you the `ABR_Data` struct with the raw trace, the sweep onsets, per-sweep polarity and artifact flags, your notes, and `TestMode` (true for every file in this tutorial). Beside them is a plain-text `…_Notes_….notes` file, the notebook's crash-safe journal, rewritten each time you add a note.

Where to go from here: [[Analyzing Your Data]] and [[Offline Analysis Classes]].

---

## Going live: the same session on real hardware 🎧

Everything above transfers unchanged. Four things are different on a rig:

1. **Turn off Test Mode.** **Settings ▸ Audio Device (ASIO)…** → untick **Test Mode — copy the stimulus into the acquisition buffer**, pick your ASIO **Device**, and set the **Player ch.** / **Recorder ch.** `[signal timing]` channel maps. Check the **Sample rate** (192 kHz by default) and press **Test Device** to confirm the driver actually grants it. If it does not, **ASIO panel…** opens the driver's own control panel, where most ASIO devices set their rate. Press **Commit**. The dialog stays open so you can see the effect. A mode or rate change rebuilds the worker at the next Start, which takes a few seconds.

   ![The audio settings dialog](images/audio-settings.png)

2. **Enter your amplifier gain.** **Amplifier gain** is the linear gain (V/V, not dB) of the amplifier between the electrodes and the recorder input, for example `10000` for ×10k. MABR divides the recording by it, so the live plot, the artifact thresholds, and the saved data are all in volts **at the electrodes**. Leave it at 1 if there is no external amplifier.

3. **Wire the timing loop-back.** Player timing channel → recorder timing channel, physically. MABR emits one pulse per stimulus onset and cuts sweeps where the pulses *actually* came back. At Start, a self-test streams a few pulses and refuses to begin if none return (`timingNotDetected`), so a dead cable fails in seconds, not after a silent block.

4. **Use a calibrated bank.** The demo bank's levels are nominal. Build yours in stimgen against a real calibration (see [[Designing Stimuli]]), or your dB values are fiction.

Then: subject on the table, electrodes checked in the live plot's latest-sweep axes, **Start**. On a rig the alignment check still runs after every run. It stays quiet when all is well and speaks up only if a run is misaligned.

---

⬅️ [[Installation]] · ➡️ **Next:** [[The Main Window]] — every control, explained.
