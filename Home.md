# MABR

**M**atlab **A**uditory **B**rainstem **R**esponse — a Windows-only MATLAB toolbox for presenting calibrated acoustic stimuli and acquiring auditory brainstem response (ABR) electrophysiology data.

Copyright © Daniel Stolzberg, PhD (`dstolz@umd.edu`). Proprietary — see `Copyright.txt` in the repository. This wiki documents the **`refactor`** branch — the ground-up rewrite built on the `+mabr` namespace.

![The MABR main window with its viewers](images/main-window.png)

---

## 🧭 Choose your path

The wiki has two tracks. Pick the one that matches what you are here to do:

### 🧑‍🔬 I want to run experiments

*Design stimuli, acquire ABR data, and analyze the files afterwards.*

| Step | Page |
| --- | --- |
| 1️⃣ Get it installed | [[Installation]] |
| 2️⃣ Do a complete session, start to finish | [[Your First Session]] — the walkthrough tutorial |
| 3️⃣ Know every control | [[The Main Window]] |
| 4️⃣ Build and calibrate stimuli | [[Designing Stimuli]] |
| 5️⃣ Run for real | [[Running an Experiment]] |
| 6️⃣ Watch and measure | [[Viewing Your Data]] |
| 7️⃣ Analyze afterwards | [[Analyzing Your Data]] |
| 🧪 No hardware? No recording rig? | [[Special Modes]] |
| 🚑 Something is wrong | [[Troubleshooting]] |

### 🛠️ I want to work on the code

*Understand the architecture, extend it, or hook something else into it.*

| Topic | Page |
| --- | --- |
| 🗺️ Where everything lives, and why | [[Developer Guide]] |
| 🏛️ The shape of the system | [[Architecture]] |
| ⚙️ The parpool acquisition engine | [[Acquisition Engine]] |
| 🔊 Stimuli: contract, stimgen bridge, scheduling | [[Stimulus Pipeline]] |
| 💾 Recording → Block → Session → `.abr` | [[Data Model and File Formats]] |
| 🧩 Custom stimuli, criteria, front ends | [[Extending MABR]] |
| 📘 Every class, member by member | [[Class Reference\|Class-Reference]] |
| ✅ The hardware-free test suite | [[Verification Suite]] |

---

## What MABR is — and is not

MABR **owns presentation and acquisition**. It decides spacing, repetition, ordering, and early-stopping; it streams the stimulus, records two channels in lock-step, extracts sweeps, and writes one file per condition.

MABR **does not generate or calibrate stimuli**. An external package supplies precomputed, calibrated waveforms — one entry per single presentation. [**stimgen**](https://github.com/dstolz/stimgen) is the suggested package and ships as an optional git submodule; it builds the stimuli and calibrates the rig. A built-in tone-pip bank (`mabr.stim.demoStimuli`) exists for testing and demos only.

MABR **does not do offline analysis** either. The `abr_analysis/` pipeline is a separate, function-based batch tool coupled to the app only through the `.abr` file format — see [[Analyzing Your Data]].

## Requirements at a glance

- **Windows** + MATLAB **R2021b or newer**
- Signal Processing, Audio, DSP System, and **Parallel Computing** Toolboxes
- An **ASIO** audio device for real recordings — but the whole program runs hardware-free in [[Testing mode|Special Modes]]

Full details: [[Installation]].
