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
| **Run** | The transport — start, pause, advance, abort — and the live readouts. |

---

## Session panel

**Subject ID** — labels the session and forms the first part of every filename. Digits are extracted (`Rat42` → `SUBJ_ID_42`); a purely alphabetic ID is used whole. Recent IDs are remembered.

**Output** — the folder that receives one `.abr` file per condition. Created if missing. Left empty, blocks are recorded and shown in the viewers but **nothing reaches disk**.

## Stimulus panel

Three buttons, and a label that tells the truth about what is loaded:

- **Design…** — opens the [stimgen](https://github.com/dstolz/stimgen) bank editor and then becomes **Adopt bank**; see [[Designing Stimuli]]. Greyed out if the submodule was never fetched.
- **Load bank…** — a stimgen `.spl`, or a `.mat` holding one-entry-per-stimulus waveforms.
- **Demo** — built-in tone pips. Uncalibrated; testing only.

The **Bank** label reads `(none loaded)` in red, then the count and source — `12 stimuli · stimgen`. **Green** means the bank is calibrated; **amber** means it is not, and the levels are relative rather than dB SPL — see the Calibration section of [[Designing Stimuli]].

## Presentation panel

**Strategy** — how the bank's entries are combined into runs:

| Setting | Behavior |
| --- | --- |
| Blocked — one stimulus per run | All repetitions of the first stimulus, then all of the second, … |
| Blocked, shuffled run order | Same, but which stimulus goes first is shuffled |
| Interleaved — A B C A B C … | One continuous run cycling through every stimulus |
| Interleaved, shuffled each cycle | Same, each cycle's order shuffled independently |
| Fully shuffled | One continuous run, every presentation shuffled |

Shuffling only **reorders** — every stimulus is presented exactly the number of times you asked for under any strategy. The intermixed strategies remove drift and order effects from the comparison between conditions; you still get one file per condition ([[Running an Experiment]] explains how).

**Repetitions** — one value for the whole bank, or **Per stimulus…** for a per-entry editor with a live total and duration estimate:

![The repetitions dialog](images/repetitions-dialog.png)

**ISI / Rate** — onset-to-onset interval; the two fields are one number seen two ways (default 21.1 Hz). If the longest stimulus does not fit inside the interval, a red `overlap!` warning appears — overlapping presentations are **summed**, not clipped, and this is almost always a mistake.

**Random** — check it and each interval is instead drawn uniformly from the `[min max]` ms bounds beside it, so the presentation rate carries no periodicity of its own. ISI/Rate grey out (no single number describes the spacing any more); the overlap warning judges against the **shortest** possible draw, and the plan's duration estimate uses the mean.

**Plan summary** — the grey line: runs, total presentations, estimated duration. It and Start go through the same code, so the preview cannot lie.

## Acquisition panel

**Advance** — when a run ends early:

| Setting | Behavior |
| --- | --- |
| All Repetitions | Play every scheduled repetition |
| Correlation Threshold | Stop once the online response correlation reaches the threshold field (after a minimum sweep count) |
| Custom… | Your own criterion function — see [[Extending MABR]] |

Greyed out and forced to *All Repetitions* under intermixed strategies: early-stopping a run that pools conditions would truncate whichever stimuli fell last.

**Artifacts** — what counts as a contaminated sweep:

| Setting | Behavior |
| --- | --- |
| None — keep every sweep | Nothing is ever flagged |
| Voltage threshold | Flag if any sample leaves ± the threshold (default ±100 mV) |
| RMS threshold | Flag if the sweep's RMS exceeds the threshold (default 30 mV) — catches sustained muscle noise a peak limit misses |

One threshold field serves both criteria (they are alternatives; each remembers its own number as you switch). **Repeat sweeps lost to artifact** re-presents rejected sweeps in make-up runs appended to the end of the schedule, so every condition still reaches its requested count.

A flagged sweep is **marked, never deleted** — the `.abr` carries the full recording plus a per-sweep `IsArtifact` flag, so offline analysis can overrule the call. Flagging removes the sweep from everything *descriptive*: the displayed average, the metrics, the SNR.

**Filters** — the display filter chain, summarized in the row; **Filters…** opens the editor:

![The filter dialog](images/filter-dialog.png)

High pass (drift), low pass (hiss), notch (mains hum) — three independent switches plus a shared Butterworth roll-off. Filtering is zero-phase (`filtfilt`), so the plotted response is the chain **as applied** and corners read −6 dB. The dialog says the important thing on its face: **saved `.abr` files always hold the raw, unfiltered trace** — filters decide how you *look* at data, never what is stored, so there is no wrong moment to change them.

> ⏯️ **Advance, Artifacts, and Filters stay live while a schedule runs.** The artifact verdict is only decided when a run finalizes, so changing the criterion mid-session is a decision about the next block, not an edit to the one in flight — exactly what you want when an electrode starts drifting an hour in. The live plot previews the new rule immediately.

## Run panel

**Lamp and state** — Idle, PrepBlock, Acquire, BlockComplete, AdvanceBlock, SchedComplete, or Error. **Sweeps** counts the current run; **r =** is the live correlation (the same number the live plot's bar shows); **rejected:** tallies artifact flags.

| Button | Effect |
| --- | --- |
| **Start** | Begin the schedule (first start of a session is slow — pool spin-up) |
| **Preview** | Same as Start, but nothing is written to disk — the Run panel banner says `PREVIEW (nothing is saved)` for as long as it is in flight |
| **Repeat** | Queue one more full block of the stimulus that just finished (blocked strategies only) |
| **Pause / Resume** | Suspend playback in place, device kept open |
| **Advance** | End the current run **now, saving it**, continue to the next |
| **Abort** | End the current run **now, saving it**, halt the schedule |

No transport button discards data.

## Menus

**File** — **Save/Load Configuration…**: everything the window owns — subject/output, the bank and its per-stimulus repetitions, strategy/advance/ISI, and the artifact/filter/audio policies — in one named `.mabrcfg` file. This is for switching between protocols on one rig; it is separate from the automatic "last used" memory every setting also has. Loading is defensive: a bank whose source file has moved is reported and left alone, and saved repetition counts are matched back **by stimulus ID**, not position.

**Settings ▸ Audio Device (ASIO)…** — device, channel maps, Testing/Stimulation-only modes; see [[Special Modes]] and the audio-settings section of [[Running an Experiment]]. Locked while a schedule runs.

**Settings ▸ Calibration…** — stimgen's calibration GUI pointed at *your* rig; see the Calibration section of [[Designing Stimuli]]. Locked while a schedule runs, and unavailable in Testing mode.

**Help** — the wiki, and **Verification Tests…** ([[Verification Suite]]).

## Toolbar

Pictogram buttons, drawn as what their window shows:

| Icon | Effect |
| --- | --- |
| 📈 a trace on axes | Raise the **Live Plot** |
| 📚 a stack of traces | Raise the **Trace Organizer** |
| 🔊 a loudspeaker | Open the **Stimulus Viewer** on the loaded bank |
| ❓ | Open this wiki |

Both viewers open automatically at Start and sit beside the main window; the buttons normally just raise them. Window positions are remembered across sessions and clamped back onto the current display, so an unplugged monitor cannot strand a window off-screen.

## Closing

Closing the window shuts down the acquisition worker and releases the audio device. A run in progress is **not** saved by closing — press **Abort** first.

---

⬅️ [[Your First Session]] · ➡️ **Next:** [[Designing Stimuli]]
