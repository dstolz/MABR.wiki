# 🖥️ The Main Window

> **Track:** 🧑‍🔬 End user · Reference for every control. For the intended path *through* them, read [[Your First Session]] first.

Open it with `>> MABR`. Under the menu bar and toolbar, the window is five titled panels stacked in the order you work through them, with a status line at the bottom:

![The main window](images/main-window.png)

| Panel | Question it answers |
| --- | --- |
| **Session** | Who is being recorded, and where do files go? |
| **Stimulus** | What sounds will be played? |
| **Presentation** | In what order, how many times, how far apart? |
| **Acquisition** | When does a condition stop? What counts as a bad sweep? How is the view filtered? |
| **Run** | The transport (start, pause, advance, abort) and the live readouts. |

Only the main window opens at launch. The viewers open at **Start** (see [Windows to open at Start](#settings)) or from the [toolbar](#toolbar).

---

## Session panel

**Subject ID** — labels the session and forms the first part of every filename. Digits are extracted (`Rat42` → `SUBJ_ID_42`); a purely alphabetic ID is used whole. The ten most recent IDs are remembered.

**Output** — the folder that receives one `.abr` file per condition (or, under [stimulation only](#acquisition-panel), one `.stimlog` per run), plus the session's plain-text `.notes` journal. **Browse…** picks one; it is created if missing, and the ten most recent folders are remembered. Left empty, blocks are recorded and shown in the viewers but **nothing reaches disk**.

## Stimulus panel

Three buttons, and a label that tells the truth about what is loaded:

- **Design…** — opens the [stimgen](https://github.com/dstolz/stimgen) bank editor and then becomes **Adopt bank**; see [[Designing Stimuli]]. Greyed out if the submodule was never fetched.
- **Load bank…** — a stimgen `.spl`, or a `.mat` holding one-entry-per-stimulus waveforms.
- **Demo** — built-in tone pips (8 and 16 kHz × 30 and 60 dB). Uncalibrated; testing only.

The **Bank** label reads `(none loaded)` in red, then the count and source — `12 stimuli · stimgen`. **Green** means the bank is calibrated; **amber** means it is not, and the levels are relative rather than dB SPL (see the Calibration section of [[Designing Stimuli]]). **Red** after a bank is loaded, with a suffix such as `· 96 kHz ≠ device 192 kHz`, means the bank was rendered at a different sample rate from the one the device is set to; reload or rebuild it, or set the rate back.

## Presentation panel

**Strategy** — how the bank's entries are combined into runs:

| Setting | Behavior |
| --- | --- |
| Blocked — one stimulus per run | All repetitions of the first stimulus, then all of the second, … |
| Blocked, shuffled run order | Same, but which stimulus goes first is shuffled |
| Interleaved — A B C A B C … | One continuous run cycling through every stimulus |
| Interleaved, shuffled each cycle | Same, each cycle's order shuffled independently |
| Fully shuffled | One continuous run, every presentation shuffled |
| Custom function… | Prompts for your own ordering function; once chosen it appears as `Custom: <name>` |

The five built-in strategies only **reorder**: every stimulus is presented exactly the number of times you asked for. The intermixed strategies remove drift and order effects from the comparison between conditions; you still get one file per condition ([[Running an Experiment]] explains how). A custom strategy is checked against the contract when you pick it and remembered by file in a saved configuration; see [[Extending MABR]].

**Repetitions** — one value for the whole bank, or **Per stimulus…** for a per-entry editor with a live total and duration estimate:

![The repetitions dialog](images/repetitions-dialog.png)

**ISI / Rate** — onset-to-onset interval; the two fields are one number seen two ways (default 21.1 Hz). If the longest stimulus does not fit inside the interval, a red `overlap!` warning appears. Overlapping presentations are **summed**, not clipped, and this is almost always a mistake.

**Random** — tick it and each interval is instead drawn uniformly from the `[min max]` ms bounds beside it, so the presentation rate carries no periodicity of its own. ISI/Rate grey out (no single number describes the spacing any more); the overlap warning judges against the **shortest** possible draw, and the plan's duration estimate uses the mean.

**Plan summary** — the grey line: runs, total presentations, estimated duration. It and Start go through the same code, so the preview cannot lie.

## Acquisition panel

**Advance** — when a run ends early:

| Setting | Behavior |
| --- | --- |
| All Repetitions | Play every scheduled repetition |
| Correlation Threshold | Stop once the online response correlation reaches the `stop at r ≥` field (after a minimum sweep count) |
| Custom… | Your own criterion function; appears as `Custom: <name>`. See [[Extending MABR]] |

Greyed out and forced to *All Repetitions* under intermixed strategies: early-stopping a run that pools conditions would truncate whichever stimuli fell last. A custom strategy that puts one stimulus in each run keeps early stopping available.

**Artifacts** — what counts as a contaminated sweep:

| Setting | Behavior |
| --- | --- |
| None — keep every sweep | Nothing is ever flagged |
| Voltage threshold | Flag if any sample leaves ± the threshold (default ±100 mV) |
| RMS threshold | Flag if the sweep's RMS exceeds the threshold (default 30 mV); catches sustained muscle noise a peak limit misses |

Thresholds are in volts **at the electrodes** once you have set the amplifier gain in the audio settings. One threshold field serves both criteria (they are alternatives; each remembers its own number as you switch). **Repeat sweeps lost to artifact** re-presents rejected sweeps in make-up runs appended to the end of the schedule, so every condition still reaches its requested count.

A flagged sweep is **marked, never deleted**. The `.abr` carries the full recording plus a per-sweep `IsArtifact` flag, so offline analysis can overrule the call. Flagging removes the sweep from everything *descriptive*: the displayed average, the metrics, the SNR.

**Filters** — the display filter chain, summarized in the row; **Filters…** opens the editor:

![The filter dialog](images/filter-dialog.png)

High pass (drift), low pass (hiss), notch (mains hum): three independent switches plus a shared Butterworth roll-off. Filtering is zero-phase (`filtfilt`), so the plotted response is the chain **as applied** and corners read −6 dB. The dialog says the important thing on its face: **saved `.abr` files always hold the raw, unfiltered trace**. Filters decide how you *look* at data, never what is stored, so there is no wrong moment to change them.

> ⏯️ **Artifacts and Filters stay live while a schedule runs.** The artifact verdict is only decided when a run finalizes, so changing the criterion mid-session is a decision about the next block, not an edit to the one in flight. That is exactly what you want when an electrode starts drifting an hour in. The live plot previews the new rule immediately.

> 📢 **Under stimulation only the whole panel is greyed out** and titled `Acquisition — n/a (STIMULATION ONLY)`. Every control in it judges, stops, or displays a recording, and that mode records nothing. See [[Special Modes]].

## Run panel

**Lamp and state** — Idle, PrepBlock, Acquire, BlockComplete, AdvanceBlock, SchedComplete, or Error. **Sweeps** counts the current run; **r =** is the live correlation the Correlation Threshold criterion judges; **rejected:** tallies artifact flags. Under stimulation only, where nothing is recorded, the two readouts show run progress (`Run k/N`) instead.

| Button | Effect |
| --- | --- |
| **Start** | Begin the schedule (first start of a session is slow while the pool spins up) |
| **Preview** | Same as Start, but nothing is written to disk |
| **Repeat** | Queue one more full block of the stimulus that just finished (blocked strategies only) |
| **Pause / Resume** | Suspend playback in place, device kept open |
| **Advance** | End the current run **now, saving it**, and continue to the next |
| **Abort** | End the current run **now, saving it**, and halt the schedule |

No transport button discards data.

While a run is in flight the panel's title says what kind of run it is, when it is not an ordinary one. The first that applies wins:

| Title | Meaning |
| --- | --- |
| `Run — TEST MODE (recording the stimulus, not a subject)` | [[Test Mode]]: the files hold the stimulus |
| `Run — STIMULATION ONLY (no recording)` | Nothing is recorded; a `.stimlog` is written per run |
| `Run — PREVIEW (nothing is saved)` | A real acquisition that writes no files |

**Status line** — the most recent event: worker startup, files saved, the alignment verdict after a run, errors.

## Menus

### File

- **Save Configuration…** / **Load Configuration…** — everything the window owns in one named `.mabrcfg` file: subject/output, the bank and its per-stimulus repetitions, strategy/advance/ISI (custom functions by file), the artifact/filter/audio settings, **which windows open at Start, the live plot's and analysis windows' look, and where every window sits**. Use it to switch between protocols on one rig. Loading is defensive: a bank whose source file has moved is reported and left alone, and saved repetition counts are matched back **by stimulus ID**, not position. Loading also moves windows that are already open onto the saved layout. Save works at any time; Load is locked while a schedule runs.
- **Recent Configurations** — the last nine configurations saved or loaded, newest first. Hover for the full path. A file that has since vanished is dropped from the list with a note on the status line.

### Settings

- **Audio Device (ASIO)…** — Test Mode, stimulation only, device, channel maps, microphone, amplifier gain, sample rate; see [the audio settings](Running-an-Experiment#the-audio-settings) and [[Special Modes]]. Locked while a schedule runs.
- **Calibration…** — stimgen's calibration GUI pointed at *your* rig; see the Calibration section of [[Designing Stimuli]]. Locked while a schedule runs, and unavailable in Test Mode.
- **Background compute workers** (default on) — do the live signal processing and the online analysis on two extra parallel-pool workers, so the live plot keeps its frame rate with the progress and analysis windows open. Takes effect at the next Start, which restarts the parallel pool. Locked while a schedule runs. See [[Compute Workers]].
- **Shut down parallel pool on exit** (default on) — delete the parallel pool when MABR closes, releasing its worker processes. A pool that is busy with someone else's work is left alone. Switch it off to keep the pool warm for other work, or to skip the 30–60 s pool start the next time you launch MABR.
- **Send blocks to trace organizer** (default on) — add each finished block to the trace organizer. Switched off, the organizer is not opened at Start and opens empty when you press its button (useful for loading a `.torg`). Takes effect immediately, mid-schedule included.
- **Windows to open at Start** — one tick per window: Live plot, Online analysis, Trace organizer, Stimulus viewer, Progress monitor, Session notes. The default is the live plot and the trace organizer. A tick opens or closes nothing now; it decides what the *next* Start comes up with. A stimulation-only schedule opens the progress monitor alone, whatever is ticked.
- **Restore settings from last session** (default on) — reopen MABR with the subject, output folder, bank, repetitions, strategy, timing, and the rest of what the last session ended with. Takes effect at the next launch. Switch it off on a shared rig that should always start from the defaults. The settings are still recorded either way, so switching it back on later works.

### Help

- **MABR Wiki** — this wiki.
- **About Test Mode…** — the [[Test Mode]] page.
- **Verification Tests…** — the hardware-free test suite as a window ([[Verification Suite]]). Locked while a schedule runs.

## Toolbar

Pictogram buttons, each drawn as what its window shows:

| Icon | Effect |
| --- | --- |
| 📈 one trace on axes | Open or raise the **Live Plot** ([[Viewing Your Data]]) |
| 📊 three rising points on axes | Open **another** online analysis window, one metric across conditions. Every press gives a new one ([[Online Analysis]]) |
| 📚 a stack of traces | Open or raise the **Trace Organizer** ([[Viewing Your Data]]) |
| 🔊 a loudspeaker | Open the **Stimulus Viewer** on the loaded bank |
| ▤ three part-filled bars | Open the **Progress Monitor**: how far the schedule has got ([[Online Analysis]]) |
| 📝 a ruled notepad | Open the **session notes** |
| 🗗 three cascaded windows | Bring **every** MABR window to the front, restoring minimized ones, and hand focus back to the main window |
| 📌 a pin | Keep the main window on top of other windows (remembered) |
| ❓ | Open this wiki |

Apart from the live plot and analysis buttons, which grey out under stimulation only (nothing is recorded for them to show), the toolbar is never disabled. A buried viewer can always be raised mid-run, and a note can always be written.

The **session notes** are a timestamped notebook for things that happen at the bench (`impedance 3.2k`, `ear plug slipped`). Type a line and press Enter (or **Add**). A note written during a run is stamped with the run and sweep it was taken at, `[R02 S0128 09:17:05] ear plug slipped`. The whole notebook is saved into every `.abr` and `.stimlog` the session writes, and to a plain-text `.notes` journal in the output folder every time you add a note, so a crash cannot lose it. The log is read-only until you right-click and tick **Editable**, which is how a typo gets fixed.

![The session notes](images/notes.png)

Window positions and sizes are remembered across sessions and clamped back onto the current display, so an unplugged monitor cannot strand a window off-screen. The first time, the viewers are laid out beside the main window rather than over it.

## Closing

Closing the window records the current settings for next time, shuts down the acquisition and compute workers, releases the audio device, and, if **Shut down parallel pool on exit** is ticked, deletes the parallel pool. A run in progress is **not** saved by closing; press **Abort** first.

---

⬅️ [[Your First Session]] · ➡️ **Next:** [[Designing Stimuli]]
