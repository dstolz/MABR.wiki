# 🎹 Designing Stimuli

> **Track:** 🧑‍🔬 End user · How sounds get into MABR, and why calibration is the part you must not skip.

MABR plays sounds; it does not create them. A stimulus package supplies precomputed, **calibrated** waveforms, so that "60 dB SPL" in your data means 60 dB SPL at the animal's ear. [stimgen](https://github.com/dstolz/stimgen) is the suggested package and ships with MABR as a submodule. Run `git submodule update --init` if the **Design…** button is greyed out.

## Building a bank with stimgen

**Design…** in the Stimulus panel opens stimgen's designer (`stimgen.StimPlayer`). Pick a stimulus type and give any parameter a **vector**. stimgen expands vectors into every combination, and *each combination becomes one MABR stimulus*:

```matlab
Frequency  = [8000 16000]      % Hz
SoundLevel = [30 60]           % dB SPL
% → 4 variants → 4 MABR stimuli
```

The designer stays **open** after you press **Adopt bank** (the same button, relabelled while the designer is up). You can tune a parameter, re-adopt, check the result in the Stimulus Viewer, and adjust again without reopening anything.

**The designer's session controls are hidden** while MABR hosts it: Reps, ISI, sample rate, Shuffle/Serial order, preview output, and Run/Pause. Every one of them duplicates a setting MABR owns. Repetitions, spacing, and ordering belong to the Presentation panel, and the sample rate belongs to the audio settings. The designer's Run button would also play through stimgen's own speaker preview rather than your rig. The per-stimulus **Play** / **Play All** preview buttons stay, because auditioning a sound is the designer's job. (An older stimgen checkout cannot hide these controls. They are then shown, and MABR ignores whatever they say.)

**Repetitions from the designer are not imported.** With the designer's Reps field hidden, the number it holds is stimgen's default of 20, which nobody chose and which is far too few for an ABR. Each adopted stimulus therefore starts at MABR's own default of **512** repetitions; set it in the Presentation panel. A `.spl` bank loaded from disk has no hidden field, so its saved Reps value is used as the starting count.

Save your bank to a `.spl` file from the designer if you want to reload it later or have a saved configuration bring it back; **Load bank…** reads it back. A bank adopted from the designer and never saved cannot be regenerated automatically (see *Sample rate* below).

Three things MABR guarantees on adopt (details in [[Stimulus Pipeline]] for the curious):

- **One stimgen variant = one MABR stimulus.** Nothing is reinterpreted.
- **Regenerated, not resampled.** Every waveform is re-synthesized from its parameters directly at your rig's sample rate, whatever rate the bank was authored at.
- **Level and frequency are translated** (`SoundLevel` → `Level` in dB, `Frequency` Hz → kHz) so saved filenames match what the offline analysis expects.

Deliberately **not** imported: stimgen's ISI and selection order. Adopting a bank never re-times or re-orders a schedule you have already set up.

## Sample rate 🎚️

Stimuli are generated at the **device sample rate**, which is a setting: **Settings ▸ Audio Device (ASIO)… ▸ Sample rate**, 192 kHz by default. Every stimulus must be rendered at that rate, so changing it regenerates the loaded bank:

- the **demo bank** is rebuilt at the new rate,
- a stimgen **`.spl`** bank is reloaded from its file and re-synthesized at the new rate (your per-stimulus repetition counts are kept),
- a bank adopted from the **designer and never saved** has nothing to regenerate from, and a **`.mat`** of ready-made waveforms can only be reloaded as it is. In either case, if the waveforms are not at the new rate, MABR leaves the bank alone, shows the mismatch on the bank label in red (`… · 96 kHz ≠ device 192 kHz`), and refuses to plan until you re-adopt or load a matching bank. Quietly resampling someone's calibrated waveforms would be worse.

A calibration is measured at one rate, so change the rate *before* you calibrate, not after.

## Inspecting what you built 🔍

The loudspeaker toolbar button opens the **Stimulus Viewer**. Select entries to overlay their waveforms and magnitude spectra. Overlaid spectra share one 0 dB reference (the loudest entry selected), so level differences stay visible:

![The Stimulus Viewer](images/stimulus-viewer.png)

The bank label in the Stimulus panel summarizes what is loaded, e.g. `12 stimuli · stimgen`: **green** when calibrated, **amber** when not (below), **red** when it cannot be played at the current sample rate.

## Calibration

**Calibration is what turns "dB" from a label into a measurement.** stimgen converts dB SPL to a voltage *through* a calibration. Without one, every level comes out at the same amplitude, so a 30/60/90 dB series would be three **identical** sounds.

**Settings ▸ Calibration…** opens stimgen's own calibration window, wired to *your rig*:

- your ASIO device,
- out on your **signal** output channel (the first player channel),
- in on your **Microphone** input channel, set in **Settings ▸ Audio Device (ASIO)…**. It is deliberately separate from the recorder channel: during acquisition that input carries an electrode, and during calibration it carries a measurement microphone,
- at your rig's **sample rate**, the same rate your stimuli are generated at.

Measuring through any other path would describe a signal chain your experiment never uses.

The procedure: measure a reference from a known-level calibrator, run the sweep, save a **`.esgc`** file, load it onto your stimuli in the designer, rebuild, and re-adopt. From then on dB SPL means dB SPL, and the bank label turns **green**.

> 🧭 Calibration is refused in [[Test Mode|Test-Mode]] (no device is opened, so the "measurement" would just be the excitation copied back to itself) and while a schedule is running (only one process can hold the ASIO device). Opening it borrows the audio device from the idle acquisition worker; the worker takes it back automatically at the next Start.

### ⚠️ A calibration made at a different rate is refused

A **filter-type** calibration (an equalization FIR from stimgen's `design_filter`) only works at the sample rate it was designed for, and MABR regenerates every stimulus at your rig's rate. A bank whose filter calibration was designed at another rate therefore **refuses to import**, with a message saying so. Either:

- recalibrate through **Settings ▸ Calibration…**, which measures at your rig's rate, or
- redesign the filter from the same calibration with `design_filter(..., SampleRate=<your rate>)`.

The tone and click lookup tables are in Hz and volts, so they are not rate-specific and need no re-measuring.

### ⚠️ What an amber bank label means

An **uncalibrated** bank still plays (MABR warns rather than refuses), but its levels are *relative*, not absolute. When you adopt one, a dialog tells you which of two cases you have:

- **No calibration at all.** MABR rescales every entry relative to the bank's own loudest one (`10^(ΔdB/20)`), so the *spacing* between levels is exact: a growth function still grows and a threshold still falls somewhere, but the absolute axis is arbitrary. The reference is the top of the bank, so this only ever attenuates; nothing gains a clipping risk it did not already have. The gain each entry was given is saved in its files as `SIG.LevelScale`.
- **Only some entries calibrated.** The bank is left untouched. Half its voltages are real and there is no common reference to rescale the rest against.

Either way the files record `SIG.Calibrated = false`. **Do not report absolute thresholds from an amber bank.** Use it for testing, teaching, and anything that only needs relative levels.

## Loading stimuli from somewhere else 📥

Any source can feed MABR. The contract is a plain `.mat` file holding a struct array in which **each entry is one presentation**: a `signal` (one calibrated waveform at your rig's sample rate, with no repetition and no padding) and an `ID`, plus optional metadata such as `Frequency` (kHz) and `Level` (dB) that flow into filenames and the offline analysis. **Load bank…** finds the struct array among the file's variables.

The full field list and validation rules are on [[Stimulus Pipeline]] (developer track), with a worked example in [[Extending MABR]].

## The demo bank 🧪

**Demo** loads `mabr.stim.demoStimuli`, a small Frequency × Level grid of gated tone pips. It exists so the software can be learned and verified with no external dependency and no hardware. It is deliberately uncalibrated and says so: never collect real data with it.

---

⬅️ [[The Main Window]] · ➡️ **Next:** [[Running an Experiment]]
