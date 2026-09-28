# 📦 Installation

> **Track:** 🧑‍🔬 End user · Next: [[Your First Session]]

## What you need

**Windows only.** `MABR.m` warns and returns immediately on any other platform. Real recordings need an **ASIO** audio device (driven through MATLAB's `audioPlayerRecorder`) with two outputs (stimulus + timing pulse) and two inputs (electrode signal + the timing pulse looped back). Consumer WDM/DirectSound devices will not appear. You can install, learn, and test MABR with no hardware at all in [[Test Mode]].

Checked at startup by `mabr.Config.verifyToolboxes`, which lists anything missing or too old:

| Requirement | Minimum version |
| --- | --- |
| MATLAB | 9.11 (**R2021b**) |
| Signal Processing Toolbox | 8.1 |
| Audio Toolbox | 1.5 |
| DSP System Toolbox | 9.1 |
| **Parallel Computing Toolbox** | 6.13 |

The Parallel Computing Toolbox is **not optional**. Acquisition runs on a parallel-pool worker so the GUI never blocks. By default MABR also starts two **background compute workers** on the same pool (**Settings ▸ Background compute workers**), so the pool is sized to three workers. If your cluster profile cannot hold three, MABR says so on the status line and does that processing in the main window for the session. Acquisition is never affected. See [[Acquisition Engine]] and [[Compute Workers]] if you want to know why.

## Install

There is no build system and no package manager. Clone the repository **with its submodules**:

```bash
git clone --recurse-submodules https://github.com/dstolz/MABR
# already cloned without them?
git submodule update --init
```

Everything lives on the **`master`** branch.

Then, from the MATLAB command window:

```matlab
cd C:\path\to\MABR
MABR
```

`MABR.m` adds every subfolder except `.git` to the MATLAB path, points the logger at `.error_logs/`, and opens the main window. That's the whole install. To keep the path between sessions, run `MABR` once and then `savepath`.

## The two submodules

Both live under `external/`, and one `git submodule update --init` fetches both.

### 🪵 granary: the logger (required)

[granary](https://github.com/dstolz/granary) at `external/granary` is where every message MABR prints comes from, and it writes the daily log file in `.error_logs/`. **Fetch it.** Without it MABR still launches, prints a one-time warning (`The granary logging package is not on the MATLAB path`), and prints to the command window, but it writes **no log file**. That file is what explains a failure after the fact, and it is what a bug report needs.

### 🎹 stimgen: stimulus design and calibration (optional)

[stimgen](https://github.com/dstolz/stimgen) at `external/stimgen` is **optional at runtime**. MABR launches, acquires, and passes its whole test suite without it. Without it you lose:

- the **Design…** button (building stimulus banks inside MABR), and
- **Settings ▸ Calibration…** (measuring your speaker).

Both grey out with an explanatory tooltip when the submodule is absent. You can still load pre-built banks from `.spl` or `.mat` files, or use the built-in demo bank. See [[Designing Stimuli]].

## ✅ Check the install (no hardware needed)

There are two equivalent ways.

**From the GUI:** launch `MABR`, then **Help ▸ Verification Tests…** and press **Run All**. Every test runs in Test Mode with no audio device.

![The verification test runner](images/test-runner.png)

**From the command window:**

```matlab
cd tests
run_all_verifications
```

A clean pass means the logger, the engine, the data pipeline, the viewers, and the file formats all work on this machine. The first run is slow while the parallel pool starts. Details: [[Verification Suite]].

## The sample rate and the fixed constants

The **device sample rate is a setting**, not a constant. It defaults to **192 kHz** and is changed in **Settings ▸ Audio Device (ASIO)…** (see [[Running an Experiment]]). Everything else follows from it:

| Quantity | Value | Meaning |
| --- | --- | --- |
| Device (DAC) sample rate | **192000 Hz** by default; a setting | The rate the ASIO device is opened at, and the rate every stimulus is rendered at |
| Storage (ADC) sample rate | ~12000 Hz, **derived** | The device rate divided by the whole number that lands closest to 12 kHz. 192, 96 and 48 kHz all give exactly 12 kHz; 44.1 kHz gives 11.025 kHz |
| `frameLength` | 1024 samples (fixed) | Samples per play/record frame |
| `maxInputBufferLength` | 2²⁶ samples (fixed) | Ring-buffer length: about 5.8 min at 192 kHz, and proportionally longer at lower rates |

Every stimulus bank must be rendered at the device rate. When you change the rate, MABR re-renders the bank at the new rate if it can (the demo bank and stimgen banks can). **Test Device** in the audio settings dialog reports the rate your ASIO driver actually grants, so a mismatch is caught before a session rather than during one.

## Runtime folders

Created on demand at the repository root. Both are gitignored and neither holds data you need to keep:

- `.runtime_data/`: the memory-mapped ring-buffer and compute-worker files. A few hundred MB, reused every session.
- `.error_logs/`: one text log per day (`error_log_<ddmmmyyyy>.txt`), written by granary. It holds **more** than the command window shows. See [[Troubleshooting]].

---

➡️ **Next:** [[Your First Session]]: a complete walkthrough, no hardware required.
