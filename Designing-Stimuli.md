# 🎹 Designing Stimuli

> **Track:** 🧑‍🔬 End user · How sounds get into MABR, and why calibration is the part you must not skip.

MABR plays sounds; it does not create them. A stimulus package supplies precomputed, **calibrated** waveforms, so that "60 dB SPL" in your data means 60 dB SPL at the animal's ear. [stimgen](https://github.com/dstolz/stimgen) is the suggested package and ships with MABR as a submodule (`git submodule update --init` if the **Design…** button is greyed out).

## Building a bank with stimgen

**Design…** in the Stimulus panel opens `stimgen.StimPlayer`. Pick a stimulus type and give any parameter a **vector** — stimgen expands vectors into every combination, and *each combination becomes one MABR stimulus*:

```matlab
Frequency  = [8000 16000]      % Hz
SoundLevel = [30 60]           % dB SPL
% → 4 variants → 4 MABR stimuli
```

The designer stays **open** after you press **Adopt bank** (the same button, relabeled) — tune a parameter, re-adopt, check it in the Stimulus Viewer, adjust again, without reopening anything. The designer's own Reps / ISI / Shuffle / Run controls are hidden while MABR hosts it: repetitions, spacing, and ordering are session settings that belong to MABR's Presentation panel, not properties of a stimulus bank. The per-stimulus **Play** preview stays — auditioning a sound is the designer's job.

Save your bank to a `.spl` file from the designer if you want to reload it later or pin it in a saved configuration; **Load bank…** reads it back.

Three things MABR guarantees on adopt (details in [[Stimulus Pipeline]] for the curious):

- **One stimgen variant = one MABR stimulus.** Nothing is reinterpreted.
- **Regenerated, not resampled.** Every waveform is re-synthesized natively at MABR's 192 kHz, whatever rate the bank was authored at.
- **Level and frequency are translated** (`SoundLevel`→`Level` in dB, `Frequency` Hz→kHz) so saved filenames match what the offline pipeline expects.

## Inspecting what you built 🔍

The loudspeaker toolbar button opens the **Stimulus Viewer** — select entries to overlay their waveforms and magnitude spectra. Overlaid spectra share one 0 dB reference (the loudest entry selected), so level differences stay visible:

![The Stimulus Viewer](images/stimulus-viewer.png)

## Calibration

**This is the step that turns "dB" from a label into a measurement.** dB SPL becomes a voltage *through* a calibration; without one, stimgen generates every level at the same amplitude — a 30/60/90 dB series would be three **identical** sounds.

**Settings ▸ Calibration…** opens stimgen's own calibration GUI wired to *your rig*: your ASIO device, your output channel, your **Microphone** input (set in the audio settings dialog — deliberately separate from the recorder channel, because acquisition records an electrode where calibration records a mic), at the same 192 kHz your stimuli are generated at. Measuring through any other path would describe a signal chain your experiment never uses.

The procedure: measure a reference from a known-level calibrator, run the sweep, save a **`.esgc`** file, load it onto your stimuli in the designer, rebuild, re-adopt. From then on dB SPL means dB SPL — and the bank label turns **green**.

> Calibration is unavailable in Testing mode (a loopback would measure the excitation fed back to itself) and while a schedule runs. Opening it borrows the audio device from the idle acquisition worker; the worker takes it back automatically on the next Start.

### ⚠️ What an amber bank label means

An **uncalibrated** bank still plays — MABR warns rather than refuses — but its levels are *relative*, not absolute:

- For a bank with **no** calibration at all, MABR rescales every entry relative to the bank's own loudest one (`10^(ΔdB/20)`), so the *spacing* between levels is exact — a growth function still grows, a threshold still falls somewhere — while the absolute axis is arbitrary. The reference is the top of the bank, so this only ever attenuates; nothing gains a clipping risk it didn't already have.
- A **partly** calibrated bank is left untouched — half its voltages are real and there is no common reference to rescale the rest against. The adopt-time warning tells you which case you have.

**Do not report absolute thresholds from an amber bank.** Use it for testing, teaching, and anything that only needs relative levels.

## Loading stimuli from somewhere else 📥

Any source can feed MABR — the contract is a plain `.mat` file holding a struct array in which **each entry is one presentation**: a `signal` (one calibrated waveform at 192 kHz, no repetition, no padding) and an `ID`, plus optional metadata like `Frequency` (kHz) and `Level` (dB) that flow into filenames and the offline pipeline. **Load bank…** finds it among the file's variables.

The full field list and validation rules are on [[Stimulus Pipeline]] (developer track), with a worked example in [[Extending MABR]].

## The demo bank 🧪

**Demo** loads `mabr.stim.demoStimuli` — a small Frequency × Level grid of gated tone pips. It exists so the software can be learned and verified with no external dependency and no hardware. It is deliberately uncalibrated and reports itself as such: never collect real data with it.

---

⬅️ [[The Main Window]] · ➡️ **Next:** [[Running an Experiment]]
