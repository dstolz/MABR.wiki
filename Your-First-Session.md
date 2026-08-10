# 🎓 Tutorial: Your First Session

> **Track:** 🧑‍🔬 End user · A complete walkthrough from launch to saved data. Works on any machine that passes [[Installation]] — **no hardware needed** until the last section.

MABR ships in **Testing (loopback)** mode by default: the outgoing stimulus is fed straight back as if it were the recorded response, so the entire program — scheduling, streaming, live plots, artifact rejection, file writing — runs exactly as it would on a rig. That makes this tutorial safe to follow along on your desk.

## The short version

1. `>> MABR` in MATLAB.
2. Type a subject ID and pick an output folder.
3. Click **Demo** to load the built-in tone-pip bank.
4. Press **Start** and watch the live plot.
5. Open the finished traces in the Trace Organizer, double-click one, and measure waves I–V.

Each condition is saved to its own `.abr` file **as soon as it finishes** — if anything goes wrong mid-session, everything recorded up to that point is already on disk.

---

## Step 1 — Launch 🚀

```matlab
>> MABR
```

The main window opens — five panels, worked top to bottom: **Session** (who and where), **Stimulus** (what to play), **Presentation** (how to order it), **Acquisition** (when to stop, what to reject), and **Run** (the transport).

![The MABR main window](images/main-window.png)

The first launch may also show a toolbox warning if something from [[Installation]] is missing — fix that first.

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

- **Strategy** — `Blocked` plays all repetitions of one stimulus, then the next. The interleaved/shuffled options intermix conditions within one continuous run; MABR still saves one file per condition. See [[Running an Experiment]].
- **Repetitions** — how many sweeps per stimulus. **Per stimulus…** opens a small editor with a live total and duration estimate.
- **ISI / Rate** — onset-to-onset spacing; the two fields are one number seen two ways. Default 21.1 Hz. **Random** switches to an interval drawn per presentation from a `[min max]` range.
- **Plan summary** — the grey line reports runs × presentations and an estimated duration. It is computed by the same code Start uses, so what you preview is what you run.

## Step 5 — Decide when a condition stops 🎯

In the Acquisition panel:

- **All Repetitions** — play everything you asked for. Predictable.
- **Correlation Threshold** — stop early once the response becomes statistically reproducible (the live `r =` value reaching your threshold, default 0.5). Strong conditions finish in a fraction of the sweeps weak ones need, which can meaningfully shorten a session. Blocked strategies only.

Leave the artifact criterion and filters at their defaults for now — they are explained in [[Running an Experiment]]. One thing worth knowing already: **saved files always hold the raw trace**; filters only change what you *see*.

## Step 6 — Start ▶️

Press **Start**.

The first start of a session is slow — **tens of seconds** — while the parallel pool spins up and the acquisition worker handshakes; the status line reports each milestone. Later starts reuse the warm worker and are quick.

Then, for each condition: the status lamp walks `PrepBlock → Acquire → BlockComplete → AdvanceBlock`, sweeps accumulate, and when your stop criterion fires, the condition is finalized, written to disk, and the next one begins. The status line names each file as it is saved.

Both viewers opened beside the main window at Start. The **Live Plot** is where you watch it happen:

![The Live Plot during an interleaved run](images/live-plot.png)

- **Top axes** — the most recent single sweep, on its own scale (a raw sweep is tens of times the size of an average). Railing, flat, or 60 Hz-dominated? Something is wrong at the electrodes. It flashes **red** when a sweep is rejected as artifact.
- **Below** — one **running mean per stimulus** in the current run: the ABR emerging from the noise. The strip along the bottom sets overlaid vs. separate panels, the time window, and the amplitude scaling.
- **Correlation bar** — how reproducible the response is right now, against your threshold.

> 🧪 **Loopback note:** in Testing mode the "response" is the stimulus itself — a tone pip far above the 10–3000 Hz display band — so the means can look empty until you open **Filters…** and widen or disable the chain. This is the display filter doing its job, not a bug.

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

```
SUBJ_ID_001_Frequency_8kHz_Level_30dB_260810T141530.abr
SUBJ_ID_001_Frequency_8kHz_Level_60dB_260810T141812.abr
...
```

The names are not cosmetic — the offline pipeline parses the stimulus parameters back out of them. `.abr` files are MAT-files; `load(file,'-mat')` gives you the `ABR_Data` struct with the raw trace, the sweep onsets, and per-sweep polarity and artifact flags. Where to go from here: [[Analyzing Your Data]].

---

## Going live: the same session on real hardware 🎧

Everything above transfers unchanged. Three things are different on a rig:

1. **Turn off Testing.** **Settings ▸ Audio Device (ASIO)…** → untick **Testing (loopback, no hardware)**, pick your ASIO **Device**, and set the **Player/Recorder** `[signal timing]` channel maps. **Test Device** confirms the driver actually grants 192 kHz. Committing a device change rebuilds the worker (a few seconds).

   ![The audio settings dialog](images/audio-settings.png)

2. **Wire the timing loop-back.** Player timing channel → recorder timing channel, physically. MABR emits one pulse per stimulus onset and cuts sweeps where the pulses *actually* came back. At Start, a self-test streams a few pulses and refuses to begin if none return (`timingNotDetected`) — a dead cable fails in seconds, not after a silent block.

3. **Use a calibrated bank.** The demo bank's levels are nominal. Build yours in stimgen against a real calibration — see [[Designing Stimuli]] — or your dB values are fiction.

Then: subject on the table, electrodes checked in the live plot's latest-sweep axes, **Start**.

---

⬅️ [[Installation]] · ➡️ **Next:** [[The Main Window]] — every control, explained.
