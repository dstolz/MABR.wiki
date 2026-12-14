# MABR

**M**atlab **A**uditory **B**rainstem **R**esponse — a Windows-only MATLAB toolbox for presenting calibrated acoustic stimuli and acquiring auditory brainstem response (ABR) electrophysiology data.

Copyright © Daniel Stolzberg, PhD (`dstolz@umd.edu`). Proprietary — see `Copyright.txt` in the repository. This wiki documents the **`master`** branch: the ground-up rewrite built on the `+mabr` namespace.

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
| 📈 Plot a metric across conditions, track progress | [[Online Analysis]] |
| 7️⃣ Analyze afterwards | [[The Analysis App\|Analysis-App]] (`MABRAnalysis`) · [[Analyzing Your Data]] · [[Offline Analysis Classes]] |
| 🔁 No hardware? No recording rig? | [[Special Modes]] · [[Test Mode]] |
| 🚑 Something is wrong | [[Troubleshooting]] |

### 🛠️ I want to work on the code

*Understand the architecture, extend it, or hook something else into it.*

| Topic | Page |
| --- | --- |
| 🗺️ Where everything lives, and why | [[Developer Guide]] |
| 🏛️ The shape of the system | [[Architecture]] |
| ⚙️ The parpool acquisition engine | [[Acquisition Engine]] |
| 🧮 The background compute workers | [[Compute Workers]] |
| 🔊 Stimuli: contract, stimgen bridge, scheduling | [[Stimulus Pipeline]] |
| 💾 Recording → Block → Session → `.abr` | [[Data Model and File Formats]] |
| 🧩 Custom stimuli, strategies, criteria, front ends | [[Extending MABR]] |
| 🔬 The `+mabr/+analysis` offline classes | [[Offline Analysis Classes]] · [[Analysis App Internals\|Analysis-App-Internals]] |
| 📘 Every class, member by member | [[Class Reference\|Class-Reference]] |
| ✅ The hardware-free test suite | [[Verification Suite]] |

---

## What MABR is — and is not

MABR **owns presentation and acquisition**. It decides spacing, repetition, ordering, and early stopping. It streams the stimulus, records two channels in lock-step, extracts sweeps, checks that every sweep landed where the plan put it, and writes one file per condition. While a schedule runs it shows the live traces, a metric plotted across conditions, and how far the schedule has got, and it keeps a notebook of timestamped notes that is saved with the data.

MABR **does not generate or calibrate stimuli**. An external package supplies precomputed, calibrated waveforms, one entry per single presentation. [**stimgen**](https://github.com/dstolz/stimgen) is the suggested package and ships as an optional git submodule; it builds the stimuli and calibrates the rig. A built-in tone-pip bank (`mabr.stim.demoStimuli`) exists for testing and demos only.

**Offline analysis is separate from the app.** It reads the saved `.abr` files and nothing else. The **Analysis App** (`MABRAnalysis`, or File ▸ Offline Analysis… in MABR) is a window for the whole of it — label, analyse, review thresholds and peaks, compare a study, export for R ([[The Analysis App|Analysis-App]]). Underneath, and for scripts, there are two ways to do it: the function-based `abr_analysis/` batch pipeline ([[Analyzing Your Data]]), and the object-oriented classes in `+mabr/+analysis` that reproduce its results with no extra toolboxes ([[Offline Analysis Classes]]).

## Requirements at a glance

- **Windows** + MATLAB **R2021b or newer**
- Signal Processing, Audio, DSP System, and **Parallel Computing** Toolboxes
- The **granary** logger submodule (required) and the **stimgen** submodule (optional): clone with `--recurse-submodules`
- An **ASIO** audio device for real recordings. Without one, the whole program runs hardware-free in [[Test Mode]]

Full details: [[Installation]].
