# ⚙️ Analysis App: settings and the conduction delay

> **Analysis App guide:** [[Overview|Analysis-App]] · [[Session & Grid|Analysis-App-Session-and-Grid]] · [[Series|Analysis-App-Series]] · [[Trials|Analysis-App-Trials]] · [[Study|Analysis-App-Study]] · [[Batch, review & export|Analysis-App-Batch-Review-and-Export]] · [[Settings|Analysis-App-Settings]] · [[Keys|Analysis-App-Keyboard-Shortcuts]] · [[Internals|Analysis-App-Internals]]

## Settings, profiles and staleness

**Settings ▸ Analysis Settings…** edits every setting of the project. There is one such window: asking again brings it forward with its edits kept. It stays on top of other windows until you close it, and the analysis window stays usable meanwhile. It has six tabs:

![The settings window, Signal tab](images/analysis-settings.png)

| Tab | What it covers |
|---|---|
| Signal | window, response window, filters, processing, acquisition modes, sweep cap, latency reference |
| Artifacts | rejection rule, feature, factor, ceiling, rig flags |
| Detection & measures | permutation test, α, seed, split-half |
| Thresholds | method, level parameter, grouping and direction (see [What a series is](Analysis-App-Series#what-a-series-is)), convention, minimum sweeps, flags |
| Peaks | the wave table and the tracking priors |
| Profiles | built-in profiles, and loading and saving `.mabraset` files |

![The settings window, Peaks tab: the wave windows](images/analysis-settings-peaks.png)

A line at the bottom lists anything that cannot work, such as too few permutations for α or a response window outside the window. **OK** and **Apply** stay disabled until it is empty. Below it, an amber **Note** (never blocking) says what is allowed but probably not meant: a cap on the sweeps per condition below the minimum a level needs (*Min sweeps*, or twice *Min per polarity*) would drop every level as insufficient.

**The project's settings govern the project.** They are stored in its `project.mat`, and every session is judged against them. The settings you last applied in any project are only the default for a *new* project.

**Staleness is per step.** Each setting belongs to the first analysis step that reads it:

segment → reject → detect → measure → thresholds → peaks

A results file records the settings each step used. A change therefore makes a session out of date from the first step it touches, and the header and Analyse button say how much has to be re-run. "Re-fit thresholds" and a peaks re-pick are instant. "Re-run from detect" is not. Nothing re-runs by itself.

**Profiles** (Settings ▸ Profile):

- **MABR default** is the recommended defaults:
  - 300–3000 Hz FIR;
  - response window 0.5–8 ms;
  - TFCE permutation test, 1000 permutations, α 0.05;
  - `perm-glm`;
  - at least 100 clean sweeps (40 per polarity) per level;
  - acquisition modes kept separate.
- **Legacy SCRATCH (2025)** reproduces the 2025 `abr_analysis/` batch pipeline:
  - Firth GLM at p = 0.75 on TFCE detections, 2000 permutations;
  - a 300–1500 Hz pass band and detrend order 1;
  - response window 0–10 ms;
  - acquisition modes pooled;
  - no sweep-count minimum.
- **Load from File… / Save Current as File…**: a `.mabraset` file you name.

The header shows "Profile: MABR default", or "(modified)" once the settings no longer match it.

## Sound conduction delay

Time zero in every `.abr` is the timing pulse: the *electrical* onset of the stimulus. The sound reaches the eardrum later, by its travel time: 0.29 ms for 10 cm of air at 343 m/s, plus any tubing. Set a delay and every latency is reported **re sound arrival**.

**Settings ▸ Analysis Settings ▸ Signal ▸ Sound conduction delay** says how the delay is known:

| Mode | Delay |
|---|---|
| None (default) | 0: latencies re the electrical onset |
| Delay (ms) | as measured |
| Speaker distance (cm) | distance ÷ speed of sound (343 m/s by default) |

A live readout shows the result ("= 0.29 ms"). **Time offset** adds a further fixed offset of the recording system on top. The *[Use it]* helper fills it with the onset rounding bias of the open session's files.

A session can override the delay and the offset (Session tab, **Overrides**). Use that when one sitting used another speaker position.

**It changes reported latencies and nothing else.** The wave windows are written, and searched, in the recording's own time, re the timing pulse, whatever the delay. So a delay never changes **what** is picked: every pick stays where it was, and every reported latency moves by exactly the delay. (Windows moved by the delay searched 0.29 ms later for 10 cm of air, and a peak near the edge of two overlapping windows could change its wave label when the delay was switched on.) The delay is a *peaks* setting: changing it re-runs the peaks step, which is instant, only to record the new offset with each pick. The following follow the delay:

- the Grid, Series and Trials time axes, which read "Time re sound arrival (ms)" and name the delay. Traces, picks **and** the wave search windows are all drawn at recording time minus the offset, so each window still covers the samples actually searched and every pick sits inside its own window;
- every reported latency, in the app and in the export (`lat_*_ms`);
- the Study's latencies, after the session is re-analysed.

**What it does not affect.** Which peak is picked, detection, thresholds and every single-trial measure are unchanged. Interpeak intervals are unchanged, being differences. The wave windows you write, and those **Use current picks as wave windows** writes, stay in recording time. The stored latencies stay raw (re the onset), so the correction is applied in exactly one place and is never applied twice.

A delay set while a session was closed makes it open out of date from *peaks*. A batch re-runs any session whose overrides changed.
