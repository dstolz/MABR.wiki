# 🧪 Running an Experiment

> **Track:** 🧑‍🔬 End user · The decisions that shape a real session (strategies, timing, stopping rules, artifact handling, the audio settings) and what happens when you press Start.

If you have not done the [[walkthrough|Your First Session]] yet, start there; this page goes deeper on each decision.

## Choosing a strategy 🔀

All five built-in strategies present every stimulus **exactly** its repetition count. Shuffling reorders; it never resamples. The choice is about what varies *together*:

- **Blocked** (`blocked`, `shuffled-blocks`): one run per stimulus. Simple, and the only strategies that allow early stopping (below). Any slow drift in the preparation lands *between* conditions, which can masquerade as a condition effect.
- **Intermixed** (`interleaved`, `shuffled-cycles`, `shuffled`): one continuous run mixing all conditions. Drift and order effects fall *evenly* across conditions, which is the clean comparison. MABR knows which stimulus fired at every onset and de-interleaves at save time, so you still get **one `.abr` per condition**.

Two practical limits on intermixed runs:

1. The whole design becomes one run, and one run must fit the ring buffer: about **5.8 minutes** of presentation at 192 kHz (longer at a lower sample rate). The plan summary shows the estimate; exceeding it refuses cleanly at Start (`Schedule:tooLong`) rather than mid-run. Blocked strategies only need one condition to fit.
2. No early stop (below).

Entries with unequal repetition counts drop out of later cycles once they are done, so the surplus stays spread out instead of clumping at the end.

### Your own order: custom strategies 🧩

Pick **Custom function…** in the Strategy dropdown and choose a `.m` file. Your function is called once, when the plan is built, with one struct describing the design (the bank, the repetition counts, the stimulus parameters as a table, the timing, and the schedule's own random stream). It returns the stimulus indices to present: a vector for one run, or a cell of vectors for several runs. Typical uses are ordering levels loudest-first within each frequency, or presenting a design in a fixed published order.

- MABR checks the function against the contract on a sample design **when you pick it**, so a malformed one is refused at selection, not at Start. It then appears as `Custom: <name>`, and a saved configuration remembers it by file.
- **Polarity is assigned for you**, balanced across the whole plan exactly as the built-ins balance it.
- A plan whose counts differ from what you asked for is warned about, not refused, since departing on purpose is a legitimate reason to write one. An index off the end of the bank is refused.
- Whether early stopping is available depends on what your function produced: one stimulus per run keeps it, intermixed runs lose it.
- A `.stimlog` or saved record names it (`custom: my_ordering`), not just `custom`.

Start from `+mabr/+stim/+strategy/custom_template.m`, which is itself a useful strategy. The full contract and worked examples are in [[Extending MABR]].

## Timing: ISI, rate, and Random ⏱️

**ISI / Rate** are one number, onset to onset (default 21.1 Hz, deliberately not a divisor of the mains frequency). Ticking **Random** draws each interval uniformly from the `[min max]` ms bounds instead, which decorrelates the presentation rate from line noise and from any periodicity in the response itself.

- The **overlap warning** judges against the *shortest* interval that can occur. One short draw is enough for two presentations to collide. Overlaps are summed, not clipped.
- A randomized plan's **duration** is an expectation (built on the mean interval), not a promise.
- The realized intervals are always recoverable afterwards from `ADC.SweepOnsets` in each saved file. Sweep extraction reads the recorded timing pulses, so nothing downstream cares how evenly the onsets were spaced.

## Alternating polarity ➕➖

A stimulus flagged `alternatePolarity` (set in the bank) has successive presentations multiplied `+1, −1, +1, …`. The repetition count is **split** between polarities, never doubled, and the polarity travels with each presentation through shuffling. Every `.abr` records the per-sweep polarity, so condensation and rarefaction averages can be separated offline. See [[Analyzing Your Data]].

## Stopping rules 🎯

**All Repetitions** plays the full train. **Correlation Threshold** watches the live split-half consistency of the response window against the pre-stimulus baseline (genuine time-locked signal, not sweeps merely looking alike). It ends the run when that reaches your threshold (default 0.5), after a minimum of 32 sweeps so a lucky handful of traces can't stop anything. The Run panel's `r =` readout shows the value it is judging. Because the acquisition worker checks for commands **every frame**, the run stops within milliseconds of the criterion firing.

Loud levels finish in a fraction of the sweeps threshold-level conditions need, so this can shorten a session substantially. Blocked strategies only: a correlation over pooled conditions is meaningless, and stopping an intermixed run would unbalance it.

**Custom…** loads your own criterion function, validated against the contract when you pick it and remembered in saved configurations. See [[Extending MABR]] for the contract and a worked example.

## Artifact rejection 🚫

Choose the criterion in the Acquisition panel (voltage peak, RMS, or none). Each sweep is judged on the **filtered** signal when its run is finalized; the live view previews the same rule as sweeps arrive, so a bad electrode is visible while it is happening.

- The thresholds are in volts **at the electrodes**, once the [amplifier gain](#the-audio-settings) is set. With the gain left at 1 behind a ×10k amplifier, every threshold is effectively 10,000 times too tight.
- Flagged sweeps are excluded from every average and metric, but **never removed from the file**. Offline analysis sees the full recording plus per-sweep flags and can overrule the call.
- **Repeat sweeps lost to artifact** schedules make-up runs (appended to the end of the plan, one stimulus each) so every condition still reaches its requested count. A budget caps them, so a permanently noisy electrode cannot make a session run forever. Clearing the checkbox mid-schedule withdraws make-up runs not yet reached.
- A count that keeps climbing in `rejected:` usually means the preparation needs attention, not more sweeps.

## Display filters 🎚️

High pass 10 Hz / low pass 3000 Hz / 60 Hz notch by default, zero-phase. They shape the live view, the analysis windows, the trace organizer, the metrics, and the artifact verdict, but **never the saved data**. Change them freely at any moment, including mid-run; the live plot's caption always names the chain in force, so a filtered view can't be mistaken for raw signal.

## The audio settings

**Settings ▸ Audio Device (ASIO)…** is locked while a schedule runs, because the worker's device is already open on what Start handed it.

![The audio settings dialog](images/audio-settings.png)

| Control | What it does |
| --- | --- |
| **Test Mode — copy the stimulus into the acquisition buffer** | No device is opened; the stimulus is copied into the acquisition buffer, and every run is checked for alignment. On by default. Greys out every device control below it except the sample rate. See [[Test Mode]] |
| **Stimulation only (no recording / no loop-back)** | Play, but record nothing; each run writes a `.stimlog`. Greys out the recorder channels, microphone and gain. See [[Special Modes]] |
| **Device** | The ASIO device. **Refresh** re-queries the system |
| **Player ch.** / **Recorder ch.** | The `[signal timing]` output and input channel maps (default `[1 2]` for both) |
| **Microphone** | The calibration mic's input channel. Separate from the recorder channels on purpose: only calibration reads it |
| **Amplifier gain** | The external amplifier's **linear** gain in V/V (e.g. `10000` for ×10k, not `80` dB). The recording is divided by it, so the live plot, artifact thresholds, metrics and saved data are volts at the electrodes. `1` = no external amplifier. Recorded in every `.abr` as `ADC.AmplifierGain` |
| **Sample rate** | The rate the device is opened at and every stimulus is rendered at (default 192 kHz). Pick one from the list or type one your device supports. The readout beside it shows the derived storage rate, e.g. `→ 12 kHz stored (÷16)`. The one setting that still matters in Test Mode |
| **ASIO panel…** | Opens the driver's own control panel. On most ASIO hardware the driver owns the rate and MATLAB only asks for it, so this is where a rate is really set |
| **Test Device** | Briefly opens the device at the selected rate and reports the rate it actually grants. A driver that won't do your rate is caught here, not mid-session |

**Commit** applies without closing: the main window updates behind the dialog, so you can see the consequence while you can still change it (above all for stimulation only, which greys out the whole Acquisition panel). Commit greys out when nothing is pending, and **Cancel** then reads **Close**.

**Changing the sample rate** is more than a device edit. On Commit, MABR re-renders the stimulus bank at the new rate, and the next Start rebuilds the acquisition worker at it. The demo bank and any bank loaded from a stimgen `.spl` are regenerated from their parameters, and your per-stimulus repetition counts are carried over. A `.mat` of pre-rendered waveforms is reloaded from its file, which only works if it holds waveforms at the new rate. A bank built in the designer and never saved cannot be regenerated at all. In those cases MABR leaves the bank alone, says so, and turns the bank label red; nothing can run until you reload or rebuild it. It never silently resamples a calibrated bank. A stimgen **filter** calibration is specific to the rate it was measured at, so recalibrate after changing the rate.

## The timing loop-back and the self-test 🔌

MABR plays two channels: your stimulus, and a **timing pulse** at every onset. The timing output must be physically looped back into the timing input, because sweeps are cut where the pulses *actually returned*: the recorded truth, not the schedule's intention.

A broken or mis-mapped loop-back cable is the most common rig problem, so **Start** runs a **self-test** first. A short synthetic pulse train streams through the real device, and if no pulse comes back the session refuses to begin (`timingNotDetected`) instead of streaming a whole silent block. The check re-runs whenever the device or channel maps change, and is skipped otherwise.

After **every** recorded run, MABR also checks that each recovered pulse lines up with the onset the plan rendered. A constant offset is just latency. A varying one (more than 50 µs of jitter on a rig) means the k-th sweep may not be the k-th presentation, and the status line reports `Alignment: MISALIGNED: …`. See [[Test Mode]] for what the check measures, and [[Troubleshooting]] if it fires.

For a deeper look at your rig's timing health (pulse recovery, latency, jitter, clock drift, amplitude margin), run the diagnostic from the tests folder:

```matlab
verify_timing_loopback('Testing',false)     % uses your saved device settings
```

See [[Verification Suite]] for what it measures.

## During the run ▶️

**Which windows open at Start** is up to you: **Settings ▸ Windows to open at Start** has one tick per window. By default the [[Live Plot|Viewing Your Data]] and the [[Trace Organizer|Viewing Your Data]] open. The live plot shows the newest sweep and the running mean per stimulus, laid out overlaid, separately, as a parameter grid, or stacked; the trace organizer gains a stacked trace as each condition lands. From the toolbar you can add, at any time:

- the **Progress Monitor**, for how far the schedule has got and what is still short;
- one or more **online analysis** windows, each plotting one metric against the stimulus parameters while the schedule runs;
- the **session notes**, for anything that happens at the bench.

The first two are described in [[Online Analysis]].

![An online analysis window](images/online-analysis.png)

With **Settings ▸ Background compute workers** on (the default), the live signal processing and the online analysis run on two extra parallel-pool workers, so opening more windows does not slow the live plot down. If the pool cannot hold them, MABR says so and does the work in the main window instead; nothing about the data changes. See [[Compute Workers]].

The transport:

| Button | Effect |
| --- | --- |
| **Pause / Resume** | Suspend in place; the device stays open |
| **Repeat** | Queue one more full block of the stimulus that just finished (blocked strategies; usable even after the schedule completes) |
| **Advance** | End the current run now, **saving it**, and continue |
| **Abort** | End the current run now, **saving it**, and halt |

Aborting an intermixed run is allowed but leaves the late-sequence stimuli with fewer sweeps than the rest.

## What lands on disk 💾

One `.abr` per condition, named so the offline tools can parse it:

```text
SUBJ_ID_<id>_Frequency_<f>kHz_Level_<L>dB_<yyMMdd'T'HHmmss>.abr
```

A blocked run saves its continuous trace; an intermixed run saves each condition's sweep windows. Either way the file holds the **raw** recording (in volts at the electrodes), the recovered sweep onsets, per-sweep polarity, per-sweep artifact flags, the amplifier gain, the session notes, and a `TestMode` flag that is `true` only for a [[Test Mode]] run. Format details: [[Data Model and File Formats]].

Beside them, a plain-text `.notes` file is the session notebook's crash-safe journal. A stimulation-only session writes one `.stimlog` per run instead of any `.abr` (see [[Special Modes]]).

## Reproducibility 🎲

Shuffling and randomized ISIs draw from the schedule's own private random stream. Building a plan never touches MATLAB's global `rng`, and setting a **Seed** (programmatically, `Schedule.Seed`) fixes a plan's order *and* its timing exactly. Custom strategies are handed the same stream, so they are reproducible too.

---

⬅️ [[Designing Stimuli]] · ➡️ **Next:** [[Viewing Your Data]]
