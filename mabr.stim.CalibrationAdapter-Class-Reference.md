# `mabr.stim.CalibrationAdapter` Class Reference

Member-by-member reference for the seam that lets stimgen calibrate **this** rig:
[+mabr/+stim/CalibrationAdapter.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bstim/CalibrationAdapter.m).

For the calibration workflow, read [[Designing Stimuli]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Why not stimgen's own adapter](#why-not-stimgens-own-adapter)
- [Properties](#properties)
- [Methods](#methods)
- [Two channels, two jobs](#two-channels-two-jobs)
- [Refuses rather than fights](#refuses-rather-than-fights)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`*` marks an abstract member of the superclass, `#` a private one.

```mermaid
classDiagram
    class HwAdapter {
        <<abstract>>
        +sample_rate()*
        +play_and_record(signal)*
        +record(nSamples)
    }

    class CalibrationAdapter {
        <<handle>>
        +Audio
        +Config
        +Controller
        +DeviceBorrowed = false
        +CalibrationAdapter(audio, cfg, controller)
        +sample_rate()
        +play_and_record(signal)
        +assertUsable()
        +borrowDevice()
        +engineHoldsDevice()
        #closeDevice(apr)
    }

    HwAdapter <|-- CalibrationAdapter
    CalibrationAdapter --> AudioSettings : Device, PlayerChannels(1), MicChannel, SampleRate
    CalibrationAdapter --> Config : DACSampleRate, frameLength
    CalibrationAdapter --> AcqController : is it idle?
    CalibrationAdapter ..> Engine : releaseDevice()
    CalibrationGui --> stimgen_Engine
    stimgen_Engine --> CalibrationAdapter

    note for CalibrationAdapter "stimgen contract is (1,:) double both ways"
```

Where the device goes:

```mermaid
sequenceDiagram
    participant App as mabr.ui.App
    participant CA as CalibrationAdapter
    participant AC as AcqController
    participant E as Engine
    participant W as worker

    App->>CA: new(Audio, Config, Controller)
    App->>CA: (via stimgen CalibrationGui)
    CA->>CA: play_and_record → assertUsable()
    CA->>AC: State == Idle?
    CA->>E: releaseDevice() (once per adapter)
    E->>W: Cmd.Release
    W-->>E: device closed
    CA->>CA: open audioPlayerRecorder on Audio.Device
    CA-->>App: measured microphone record
    Note over W: next Engine.prep reopens the device
```

## Inheritance

```matlab
classdef CalibrationAdapter < stimgen.calibration.HwAdapter
```

stimgen's hardware contract is two methods: `sample_rate()` and
`play_and_record(signal)`. `record(nSamples)` is concrete on the superclass (a silent
`play_and_record`) and is what the reference measurement uses.

> ⚠️ **This class can only load where the optional submodule is on the path**, because its
> superclass is stimgen's. Callers guard on `mabr.stim.stimgenAvailable`, and
> `mabr.ui.App` greys **Settings ▸ Calibration…** with an explanatory tooltip otherwise.

MABR does **not** implement `stimgen.HardwareHost`. That is a TDT/RPvds buffer protocol,
and MABR owns playback through its own worker.

## Why not stimgen's own adapter

`stimgen.calibration.WindowsSoundCardAdapter` opens whatever Windows offers by default. A
calibration measured through a different device, at a different rate, on a different
output than the one that will present the stimuli describes a signal chain the experiment
never uses.

**The whole point of calibrating is that the number is about this rig.**

### Rate is not bookkeeping either

`sample_rate()` reports `Config.DACSampleRate`, and the device is opened at it. That rate
is the rig's **device setting**, `mabr.AudioSettings.SampleRate` (192 kHz by default),
turned into a `Config` by `AudioSettings.config()`. It is not a constant.
`mabr.stim.fromStimgen` regenerates every stimulus at the DAC rate, and stimgen's
`design_filter` produces a **rate-specific FIR** equalization, so a calibration measured
at any other rate would be applied to signals it does not describe.

Three things follow from that:

- **The constructor reconciles its two arguments.** A `Config` and an `AudioSettings` can
  only disagree about one thing here, and it is the one that matters most. If
  `cfg.DACSampleRate ~= audio.SampleRate`, the adapter logs the disagreement and rebuilds
  its `Config` from `audio.config()`. The device setting wins, because that is the rate
  the device will actually be opened at.
- **The granted rate is checked.** After opening the `audioPlayerRecorder`,
  `play_and_record` asserts the device actually runs at the requested rate
  (`mabr:stim:CalibrationAdapter:sampleRate`) and points the user at the ASIO control
  panel. On most ASIO hardware the driver owns the rate, so asking for one does not
  guarantee getting it.
- **A filter calibration from another rate is refused on import.** `fromStimgen`
  translates stimgen's filter-rate assertion into `mabr:stim:fromStimgen:calibrationRate`
  with a remedy: recalibrate through **Settings ▸ Calibration…** (which measures at the
  DAC rate), or redesign the filter with `design_filter(...,SampleRate=<DAC rate>)`.

## Properties

All `SetAccess = private`.

| Property | Default / Type | Role |
|---|---|---|
| `Audio` | `(1,1) mabr.AudioSettings` | Device, output channel, mic channel, and sample rate |
| `Config` | `mabr.Config` | Supplies `DACSampleRate` and `frameLength`. Always agrees with `Audio.SampleRate` (see above) |
| `Controller` | `mabr.ui.AcqController`, or empty | The controller to check before opening the device, when there is one |
| `DeviceBorrowed` | `false` | Has the worker already been asked to hand the device back? |

`Controller` is **held rather than searched for**. A calibration launched from
`mabr.ui.App` knows its own controller, and scanning every open figure to rediscover it
would be both fragile and a way to find somebody else's.

`DeviceBorrowed` makes `borrowDevice` **one request per adapter**, not one per
measurement. A calibration sweep is hundreds of `play_and_record` calls. The flag is set
*before* the request is sent, so a failed request is not retried on every sweep either.

## Methods

| Method | What it does |
|---|---|
| `CalibrationAdapter(audio,cfg,controller)` | Construct. Every argument is optional: `audio` defaults to `mabr.AudioSettings.loadPrefs()`, `cfg` to `audio.config()`, and `controller` to none |
| `sample_rate()` | `Config.DACSampleRate` |
| `play_and_record(signal)` | Play on the rig's output channel and return what the microphone heard, sample-aligned and the same length. Calls `assertUsable` first |
| `assertUsable()` | Everything that must be true before a device is opened. Ends by calling `borrowDevice` |
| `borrowDevice()` | Take the ASIO device off the idle worker, once per adapter |
| `engineHoldsDevice()` | True when a controller is held and its `State` is anything but `mabr.ui.ProgState.Idle` |

Private: `closeDevice(apr)` releases and deletes the `audioPlayerRecorder`, swallowing
errors. It runs on both the success and the error path.

### Inside `play_and_record`

1. The excitation is taken as a column of doubles and **zero-padded to a whole number of
   frames** (`Config.frameLength`), so the last partial frame needs no special case. The
   padding is trimmed off the result.
2. An `audioPlayerRecorder` is opened at `Config.DACSampleRate`, `'32-bit float'`, playing
   on `PlayerChannels(1)` and recording on `MicChannel` (and on `Audio.Device` when one is
   named).
3. The granted rate is checked, then the signal is streamed frame by frame.
4. **Underruns and overruns are reported, not swallowed.** A dropout corrupts a
   measurement silently: the recording still has the right length, just not the right
   samples. Any nonzero count is logged as a critical line telling the user to treat the
   result as suspect.
5. The result is returned as a `(1,:)` row.

> 💡 **stimgen's contract is `(1,:) double` both ways**, so `play_and_record` transposes
> on the way out. MABR's own audio path works in columns.

## Two channels, two jobs

| Direction | Setting | Carries |
|---|---|---|
| Out | `AudioSettings.PlayerChannels(1)` | The signal channel, the same one `Schedule.renderSpec` puts stimuli on |
| In | `AudioSettings.MicChannel` | The measurement microphone |

`MicChannel` is deliberately **not** `RecorderChannels(1)`. During acquisition that input
carries an electrode; during calibration it carries a microphone. They are two patchings
of one device, so they are two settings. Set it in **Settings ▸ Audio Device (ASIO)…**.

## Refuses rather than fights

`assertUsable` blocks two situations outright:

| Situation | Why |
|---|---|
| **Test Mode** (`Audio.Testing`) | No device would be opened, and the "measurement" would be the excitation copied straight back into the acquisition buffer: a number about nothing |
| Controller not `Idle` | Only one process can hold an ASIO device. The worker owns it for the duration of a schedule, and a second open fails, or worse, half-succeeds |

And one it handles rather than blocks:

**The device is not free just because nothing is running.** The worker opens its
`audioPlayerRecorder` on the first `prep` and keeps it until `kill`, which is what keeps
block-to-block latency down. So *idle* does **not** mean *device free*.
`borrowDevice` calls `mabr.acq.Engine.releaseDevice()` once. Without it, the first
calibration measurement after any acquisition would fail to open the device and the only
remedy would be restarting MABR. The worker reopens on its next `prep`, so nothing is lost
but the first block's device-open latency. With no controller (or one with no live
`Engine`) there is nothing to borrow from, and the call only sets the flag.

## Error identifiers

| Identifier | Raised by | When |
|---|---|---|
| `mabr:stim:CalibrationAdapter:testingMode` | `assertUsable` | Test Mode is on |
| `mabr:stim:CalibrationAdapter:deviceBusy` | `assertUsable` | The acquisition controller is not idle |
| `mabr:stim:CalibrationAdapter:emptySignal` | `play_and_record` | The excitation signal is empty |
| `mabr:stim:CalibrationAdapter:sampleRate` | `play_and_record` | The device granted a rate other than `Config.DACSampleRate` |

## Usage

```matlab
if ~mabr.stim.stimgenAvailable()
    error('stimgen submodule is not on the path');
end

adapter = mabr.stim.CalibrationAdapter(app.Audio, app.Config, app.Controller);
eng     = stimgen.calibration.Engine(adapter);
stimgen.calibration.CalibrationGui(eng);
```

That is exactly what **Settings ▸ Calibration…** does: stimgen owns calibration, MABR
owns the rig.

Headless, from the saved device preferences:

```matlab
adapter = mabr.stim.CalibrationAdapter();       % AudioSettings.loadPrefs(), its own Config
adapter.assertUsable();
rec = adapter.play_and_record(excitation);      % (1,:) double in and out
fprintf('measured at %g Hz\n', adapter.sample_rate());
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Designing Stimuli]] — the calibration workflow, and what a bank without one means
- [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — `Device`, `PlayerChannels`, `MicChannel`, `SampleRate`
- [[mabr.Config|mabr.Config-Class-Reference]] — `DACSampleRate`
- [[mabr.stim.fromStimgen|mabr.stim.fromStimgen-Class-Reference]] — where a rate-mismatched filter calibration is refused
- [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]] — `Release`, and why it exists
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — `releaseDevice`
- [[Test Mode]] — why a calibration refuses to run under it
- [stimgen wiki: Calibrating Your Rig](https://github.com/dstolz/stimgen/wiki/Calibrating-Your-Rig)
