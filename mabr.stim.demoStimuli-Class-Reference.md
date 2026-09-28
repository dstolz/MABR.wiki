# `mabr.stim.demoStimuli` Function Reference

Reference for the built-in tone-pip bank that lets MABR run end to end with no stimulus
package and no hardware:
[+mabr/+stim/demoStimuli.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/demoStimuli.m).

It is a **testing and demo convenience only**. MABR does not generate or calibrate stimuli
in production; see [[Designing Stimuli]] for the real route, and [[Stimulus Pipeline]]
for the contract this bank is an example of.

## Table of contents

- [Signature](#signature)
- [What it builds](#what-it-builds)
- [Deliberately uncalibrated, and says so](#deliberately-uncalibrated-and-says-so)
- [Who uses it](#who-uses-it)
- [Usage](#usage)
- [See also](#see-also)

## Signature

```matlab
set = mabr.stim.demoStimuli()
set = mabr.stim.demoStimuli(cfg)
set = mabr.stim.demoStimuli(cfg, Name=Value)
```

**Returns a `mabr.stim.StimulusSet`**, not a struct array, so it goes straight into a
`Schedule`: `mabr.stim.Schedule(mabr.stim.demoStimuli(cfg), cfg)`.

| Argument | Default | Meaning |
|---|---|---|
| `cfg` | `mabr.Config` | Supplies `DACSampleRate`, the rate the pips are synthesized at |
| `Frequencies` | `[8 16]` | kHz |
| `Levels` | `[30 60]` | dB (nominal; see below) |
| `PipDuration` | `0.005` | s, one pip |
| `Repetitions` | `256` | Written onto every entry as the starting repetition count the GUI picks up |

## What it builds

A `Frequencies × Levels` grid of gated tone pips, frequency-major, **one single pip per
entry**: the shape an external stimulus package is expected to supply. Repetition, spacing,
and ordering are not its business; those come from `mabr.stim.Schedule`.

Each pip is `sin(2π·f·t)` under a Blackman-Harris window of `round(Fs·PipDuration)`
samples, scaled by `10^((Level − 80)/20)`.

| Field | Value |
|---|---|
| `signal` | The windowed pip, `single` |
| `ID` | `'<f>kHz_<L>dB'`, e.g. `'8kHz_30dB'` |
| `SampleRate` | `cfg.DACSampleRate` |
| `Repetitions` | The `Repetitions` option |
| `Frequency` | kHz |
| `Level` | dB |
| `Polarity` | `1` (a passthrough field; alternating polarity is the separate, reserved `alternatePolarity`, which this bank leaves off) |
| `Calibrated` | `false` |

No `informativeParams` is declared, so `StimulusSet` infers them from the numeric scalar
extras: `Frequency`, `Level`, and the constant `Polarity`. Only `Frequency` and `Level`
vary, which is what `paramTable(...).Varying` reports and what the live view labels and
groups by.

The set's `Source` is `Kind = 'demo'` with `Generated` stamped now, so `describeSource()`
reads `built-in demo (uncalibrated)`.

Because it is generated at `cfg.DACSampleRate`, the bank can always be rebuilt at a new
device rate. `mabr.ui.App.retuneStimuli` does exactly that when the sample rate changes.

## Deliberately uncalibrated, and says so

The level-to-amplitude mapping (`Level − 80` dB re full scale) is arbitrary. It gives a
level series that behaves like one (a 30 dB step is a 31.6× amplitude ratio) without
claiming anything about SPL.

`Calibrated = false` is **stated rather than left absent**. An absent field means "never
said", which `StimulusSet.isCalibrated` reports as *unknown*, and viewers must not read
that as either answer. This bank knows it is uncalibrated, and saying so is what turns the
bank label amber in the main window.

## Who uses it

- The **Demo** button on the main window's Stimulus panel.
- `mabr.ui.App` again, whenever a demo bank has to be rebuilt: `retuneStimuli` after a
  device-rate change, and `applyConfigStimuli` when a `.mabrcfg` naming the demo bank is
  loaded. Both rebuild it with the default options.
- The verification suite, which needs a bank with no external dependency and no
  hardware. About half of the `verify_*` scripts build their bank here.
- Anyone writing a stimulus source of their own: it is the smallest complete worked example
  of the entry contract.

## Usage

```matlab
cfg = mabr.Config;

set = mabr.stim.demoStimuli(cfg);                    % 2 x 2: 8/16 kHz at 30/60 dB
set = mabr.stim.demoStimuli(cfg, Frequencies=[4 8 16 32], ...
                                  Levels=0:10:80, Repetitions=512);

fprintf('%d stimuli, %s\n', set.numStimuli(), set.describeSource());

sch = mabr.stim.Schedule(set, cfg);
sch.Strategy = 'interleaved';
sch.build();
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.stim.StimulusSet|mabr.stim.StimulusSet-Class-Reference]] — what it returns, and the contract it follows
- [[mabr.stim.fromStimgen|mabr.stim.fromStimgen-Class-Reference]] — the production route to a calibrated bank
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — what presents it
- [[Stimulus Pipeline]] — the stimulus contract in full
- [[Verification Suite]] — where it is used most
- [[Test Mode]] — running it through the whole pipeline with no device
