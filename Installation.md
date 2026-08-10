# 📦 Installation

> **Track:** 🧑‍🔬 End user · Next: [[Your First Session]]

## What you need

**Windows only.** `MABR.m` warns and returns immediately on any other platform. Real recordings need an **ASIO** audio device (driven through MATLAB's `audioPlayerRecorder`) — but you can install, learn, and test MABR with no hardware at all in [[Special Modes|Testing mode]].

Checked at startup by `mabr.Config.verifyToolboxes`, which lists anything missing or too old:

| Requirement | Minimum version |
| --- | --- |
| MATLAB | 9.11 (**R2021b**) |
| Signal Processing Toolbox | 8.1 |
| Audio Toolbox | 1.5 |
| DSP System Toolbox | 9.1 |
| **Parallel Computing Toolbox** | 6.13 |

The Parallel Computing Toolbox is **not optional** — acquisition runs on a parallel-pool worker so the GUI never blocks. See [[Acquisition Engine]] if you want to know why.

## Install

There is no build system and no package manager. Clone the repository — with the stimgen submodule, if you plan to design stimuli in MABR (recommended):

```bash
git clone --recurse-submodules https://github.com/dstolz/MABR
# already cloned without it?
git submodule update --init
```

Then, from the MATLAB command window:

```matlab
cd C:\path\to\MABR
MABR
```

`MABR.m` adds every subfolder except `.git` to the MATLAB path and opens the main window. That's the whole install.

## The stimgen submodule 🎹

[stimgen](https://github.com/dstolz/stimgen) lives at `external/stimgen` and is **optional at runtime**: MABR launches, acquires, and passes its whole test suite without it. What you lose without it:

- the **Design…** button (building stimulus banks inside MABR), and
- **Settings ▸ Calibration…** (measuring your speaker).

Both grey out with an explanatory tooltip when the submodule is absent. You can still load pre-built banks from `.spl` or `.mat` files, or use the built-in demo bank. See [[Designing Stimuli]].

## ✅ Check the install — no hardware needed

Two equivalent ways:

**From the GUI** — launch `MABR`, then **Help ▸ Verification Tests…** and press **Run All**. Every test runs in loopback mode with no audio device.

**From the command window:**

```matlab
cd tests
run_all_verifications
```

A clean pass means the engine, data pipeline, viewers, and file formats all work on this machine. Details: [[Verification Suite]].

## Hardware constants (fixed, not settings)

These live in `mabr.Config` and are compiled-in assumptions — the ring buffer and sweep windowing depend on them:

| Constant | Value | Meaning |
| --- | --- | --- |
| `DACSampleRate` | 192000 Hz | Playback / full-duplex record rate |
| `ADCSampleRate` | 12000 Hz | Decimated storage & analysis rate (÷16) |
| `frameLength` | 1024 | Samples per play/record frame |
| `maxInputBufferLength` | 2²⁶ | Ring buffer length (~5.8 min at 192 kHz) |

Every stimulus bank must be rendered at 192 kHz; **Test Device** in the audio settings dialog reports the rate your ASIO driver actually grants, so a mismatch is caught before a session rather than during one.

## Runtime folders

Created on demand at the repository root, both gitignored:

- `.runtime_data/` — the memory-mapped ring-buffer files
- `.error_logs/` — logger output (see [[Troubleshooting]])

---

➡️ **Next:** [[Your First Session]] — a complete walkthrough, no hardware required.
