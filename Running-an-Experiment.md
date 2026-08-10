# 🧪 Running an Experiment

> **Track:** 🧑‍🔬 End user · The decisions that shape a real session — strategies, timing, stopping rules, artifact handling — and what happens when you press Start.

If you have not done the [[Your First Session|walkthrough]] yet, start there; this page goes deeper on each decision.

## Choosing a strategy 🔀

All five strategies present every stimulus **exactly** its repetition count — shuffling reorders, it never resamples. The choice is about what varies *together*:

- **Blocked** (`blocked`, `shuffled-blocks`) — one run per stimulus. Simple, and the only strategies that allow early stopping (below). Any slow drift in the preparation lands *between* conditions, which can masquerade as a condition effect.
- **Intermixed** (`interleaved`, `shuffled-cycles`, `shuffled`) — one continuous run mixing all conditions. Drift and order effects fall *evenly* across conditions, which is the clean comparison. MABR knows which stimulus fired at every onset and de-interleaves at save time, so you still get **one `.abr` per condition**.

Two practical limits on intermixed runs:

1. The whole design becomes one run, and one run must fit the ring buffer — about **5.8 minutes** of presentation at 192 kHz. The plan summary shows the estimate; exceeding it refuses cleanly at Start (`Schedule:tooLong`) rather than mid-run. Blocked strategies only need one condition to fit.
2. No early stop (below).

Entries with unequal repetition counts drop out of later cycles once they are done, so the surplus stays spread out instead of clumping at the end.

## Timing: ISI, rate, and Random ⏱️

**ISI / Rate** are one number, onset-to-onset (default 21.1 Hz — deliberately not a divisor of the mains frequency). Checking **Random** draws each interval uniformly from the `[min max]` ms bounds instead, decorrelating the presentation rate from line noise and from any periodicity in the response itself.

- The **overlap warning** judges against the *shortest* interval that can occur — one short draw is enough for two presentations to collide. Overlaps are summed, not clipped.
- A randomized plan's **duration** is an expectation (built on the mean interval), not a promise.
- The realized intervals are always recoverable afterwards from `ADC.SweepOnsets` in each saved file — sweep extraction reads the recorded timing pulses, so nothing downstream cares how evenly the onsets were spaced.

## Alternating polarity ➕➖

A stimulus flagged `alternatePolarity` (set in the bank) has successive presentations multiplied `+1, −1, +1, …`. The repetition count is **split** between polarities, never doubled, and the polarity travels with each presentation through shuffling. Every `.abr` records the per-sweep polarity, so condensation and rarefaction averages can be separated offline — see [[Analyzing Your Data]].

## Stopping rules 🎯

**All Repetitions** plays the full train. **Correlation Threshold** watches the live split-half consistency of the response window against the pre-stimulus baseline — genuine time-locked signal, not sweeps merely looking alike — and ends the run when it reaches your threshold (default 0.5), after a minimum sweep count so a lucky handful of traces can't stop anything. Because the acquisition worker checks for commands **every frame**, the run stops within milliseconds of the criterion firing.

Loud levels finish in a fraction of the sweeps threshold-level conditions need, so this can shorten a session substantially. Blocked strategies only — a correlation over pooled conditions is meaningless, and stopping an intermixed run would unbalance it.

**Custom…** loads your own criterion function — validated against the contract when you pick it, remembered in saved configurations. See [[Extending MABR]] for the contract and a worked example.

## Artifact rejection 🚫

Choose the criterion in the Acquisition panel (voltage peak, RMS, or none). Judged per sweep on the **filtered** signal at finalization; the live view previews the same rule as sweeps arrive, so a bad electrode is visible while it is happening.

- Flagged sweeps are excluded from every average and metric, but **never removed from the file** — offline analysis sees the full recording plus per-sweep flags and can overrule the call.
- **Repeat sweeps lost to artifact** schedules make-up runs (appended to the end of the plan, one stimulus each) so every condition still reaches its requested count. A budget caps them — a permanently noisy electrode cannot make a session run forever. Clearing the checkbox mid-schedule withdraws make-up runs not yet reached.
- A sweep count that keeps climbing through `rejected:` usually means the preparation needs attention, not more sweeps.

## Display filters 🎚️

High pass 10 Hz / low pass 3000 Hz / 60 Hz notch by default, zero-phase. They shape the live view, the trace organizer, the metrics, and the artifact verdict — **never the saved data**. Change them freely at any moment, including mid-run; the live plot's caption always names the chain in force, so a filtered view can't be mistaken for raw signal.

## The audio settings

**Settings ▸ Audio Device (ASIO)…** (locked while a schedule runs — the worker's device is already open on what Start handed it):

![The audio settings dialog](images/audio-settings.png)

- **Testing (loopback, no hardware)** — the whole program with no device; see [[Special Modes]]. Greys out everything below it.
- **Stimulation only (no recording / no loop-back)** — play, but record nothing; see [[Special Modes]].
- **Device** — the ASIO device; **Refresh** re-queries.
- **Player ch. / Recorder ch.** — the `[signal timing]` output and input channel maps.
- **Microphone** — the calibration mic's input channel. Separate from the recorder channels on purpose; only calibration reads it.
- **Test Device** — briefly opens the device and reports the sample rate it actually grants; a driver that won't do 192 kHz is caught here, not mid-session.

**Commit** applies without closing (the main window updates behind the dialog, so you can see the consequence while you can still change it); **Cancel** discards what wasn't committed and reads **Close** once nothing is pending.

## The timing loop-back — and the self-test 🔌

MABR plays two channels: your stimulus, and a **timing pulse** at every onset. The timing output must be physically looped back into the timing input, because sweeps are cut where the pulses *actually returned* — the recorded truth, not the schedule's intention.

A broken or mis-mapped loop-back cable is the most common rig problem, so `Start` runs a **self-test** first: a short synthetic pulse train streams through the real device, and if no pulse comes back the session refuses to begin (`timingNotDetected`) instead of streaming a whole silent block. The check re-runs whenever the device or channel maps change, and is skipped otherwise.

For a deeper look at your rig's timing health — pulse recovery, latency, jitter, clock drift, amplitude margin — run the diagnostic from the tests folder:

```matlab
verify_timing_loopback('Testing',false)     % uses your saved device settings
```

See [[Verification Suite]] for what it measures.

## During the run ▶️

The [[Viewing Your Data|Live Plot]] shows the newest sweep, the running mean per stimulus, and the correlation bar; the [[Viewing Your Data|Trace Organizer]] gains a stacked trace as each condition lands. The transport:

| Button | Effect |
| --- | --- |
| **Pause / Resume** | Suspend in place; the device stays open |
| **Repeat** | Queue one more full block of the stimulus that just finished (blocked strategies; usable even after the schedule completes) |
| **Advance** | End the current run now, **saving it**, and continue |
| **Abort** | End the current run now, **saving it**, and halt |

Aborting an intermixed run is allowed but leaves the late-sequence stimuli with fewer sweeps than the rest.

## What lands on disk 💾

One `.abr` per condition, named so the offline pipeline can parse it:

```
SUBJ_ID_<id>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

A blocked run saves its continuous trace; an intermixed run saves each condition's sweep windows. Either way the file holds the **raw** recording, the recovered sweep onsets, per-sweep polarity, and per-sweep artifact flags. Format details: [[Data Model and File Formats]].

## Reproducibility 🎲

Shuffling and randomized ISIs draw from the schedule's own private random stream — building a plan never touches MATLAB's global `rng`, and setting a **Seed** (programmatically, `Schedule.Seed`) fixes a plan's order *and* its timing exactly.

---

⬅️ [[Designing Stimuli]] · ➡️ **Next:** [[Viewing Your Data]]
