# `mabr.AudioSettings` Class Reference

Member-by-member reference for the rig's audio setup — the ASIO device, the rate it is
opened at, the channel mapping, the external amplifier's gain, and the two mode switches
that decide whether a device is opened at all:
[+mabr/AudioSettings.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/AudioSettings.m).

For the dialog that edits one, see [[Running an Experiment]]; for the two modes, see
[[Special Modes]] and [[Test Mode]]; for the wiring itself, see [[Installation]].

## Table of contents

- [Class diagram](#class-diagram)
- [Three modes, and which wins](#three-modes-and-which-wins)
- [The sample rate reaches beyond the device](#the-sample-rate-reaches-beyond-the-device)
- [Amplifier gain: volts at the electrodes](#amplifier-gain-volts-at-the-electrodes)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [A config control, not a live one](#a-config-control-not-a-live-one)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member; `<<value>>` a value class (a copy, never shared). Defaults are
shown where the default is a decision.

```mermaid
classDiagram
    class AudioSettings {
        <<value>>
        +Device = ""
        +SampleRate = 192000
        +PlayerChannels = [1 2]
        +RecorderChannels = [1 2]
        +Testing = true
        +StimulationOnly = false
        +MicChannel = 1
        +AmplifierGain = 1
        +isStimulationOnly()
        +recordingGain()
        +config()
        +describe()
        +probeSampleRate()
        +toStruct()
        +availableDevices()$
        +loadPrefs()$
        +savePrefs(obj)$
        +fromStruct(s)$
        +coerceGain(v, default)$
    }

    AudioSettingsDialog --> AudioSettings : edits, Commit applies
    App --> AudioSettings : owns and persists
    AudioSettings ..> Config : config() builds Config(SampleRate)
    App ..> Schedule : Device/channels/StimulationOnly
    App ..> AcqController : AmplifierGain = recordingGain()
    CalibrationAdapter --> AudioSettings : Device, PlayerChannels(1), MicChannel, config()
    Schedule ..> worker_loop : per-block render spec
```

Where each setting lands:

```mermaid
flowchart TB
    AS[AudioSettings]
    AS -->|"config()"| CFG["mabr.Config(SampleRate)<br/>→ App, StimulusSet, Schedule, controller"]
    AS -->|Device, PlayerChannels,<br/>RecorderChannels,<br/>StimulationOnly| SCH[Schedule]
    SCH -->|render spec, per block| WL["worker_loop.prepare_device"]
    AS -->|Testing| ENG["Engine — baked in at parfeval time"]
    AS -->|"recordingGain()"| PIPE["AcqController.AmplifierGain<br/>→ Pipeline divides the signal"]
    AS -->|Device, PlayerChannels 1,<br/>MicChannel| CAL[CalibrationAdapter]
    WL --> D1["audioPlayerRecorder<br/>(normal)"]
    WL --> D2["audioDeviceWriter<br/>(stimulation only)"]
    WL --> D3["no device — stimulus copied<br/>into the ring (Test Mode)"]
```

## Three modes, and which wins

| Mode | Device opened | Recorded | Loop-back self-test |
|---|---|---|---|
| Normal | `audioPlayerRecorder`, full duplex | signal + timing | Yes, `AcqController.verifyTimingLoop` |
| `StimulationOnly` | `audioDeviceWriter`, output only | **nothing** — one `.stimlog` per run instead | Skipped — there is no input to loop back to |
| `Testing` (Test Mode) | none at all | the **stimulus itself**, signal and timing columns copied frame by frame into the acquisition ring | Yes (the copied timing column exercises the identical path) |

**`Testing` wins wherever both are somehow set.** It opens no device, so there is nothing
for stimulation-only to be a mode *of*. `AudioSettingsDialog.readControls` forces
`StimulationOnly` false under `Testing`, and `isStimulationOnly()` is the backstop for a
hand-edited pref or an old configuration file holding both flags.

> 🔑 **`Testing` is Test Mode — the property keeps its old name.** It is what prefs and
> every `.mabrcfg` ever saved call it, and renaming a stored field to improve a label
> would cost every one of those files its setting. A Test Mode run is a *full* run —
> blocks, metrics, `.abr` files — whose samples are the stimulus, which is what lets
> `AcqController.alignmentCheck` hold each recorded sweep against the presentation the
> schedule placed there. Every file it writes is marked `TestMode`. See [[Test Mode]].

### Why `StimulationOnly` exists

Playback and the timing pulse go out; nothing is recorded. It is for rigs where another
system does the recording — or none does. Because `prepare_device` opens an
**output-only** `audioDeviceWriter` rather than a full-duplex device whose input is
discarded, the mode also runs on hardware with **no input channels at all**.

Both play columns are still emitted: a timing pulse is as much an output as the signal,
and something downstream is very likely reading it. What such a run saves in place of the
`.abr` files it cannot produce is a `.stimlog` — see
[[mabr.data.io|mabr.data.io-Class-Reference]] and [[Data Model and File Formats]].

> 🔑 **`Testing` is baked into the worker at `parfeval` time; `StimulationOnly` rides
> per block in the render spec.** That is why changing `Testing` forces
> `App.ensureController` to rebuild the worker, while switching stimulation-only costs
> nothing — `prepare_device` rebuilds the device on every `Prep` anyway.

## The sample rate reaches beyond the device

`SampleRate` is the rate the ASIO device is opened at — and therefore also the rate every
stimulus must already be rendered at (`mabr.stim.StimulusSet` refuses any other) and the
rate the ring buffer is clocked at. `config()` is the **one place** it becomes a
[[mabr.Config|mabr.Config-Class-Reference]]; everything downstream reads the rate off that
Config, so the schedule, sweep extraction and finalization cannot run on three clocks.

Committing a new rate is therefore not a device edit. `mabr.ui.App.applyAudioSettings`
rebuilds `app.Config` from it (`applySampleRate`), re-renders the bank at the new rate
where the bank's own `Source` allows (`retuneStimuli`), and `ensureController` rebuilds
the acquisition controller — which captured its Config at construction.

The **analysis rate is not a second setting.** `mabr.Config` derives it by integer
decimation (12 kHz for 192/96/48 kHz; 11.025 kHz for the 44.1 kHz family), because sweep
extraction windows the ring with a whole stride. There is no way to pick a pair that
cannot actually be resampled between.

Asking for a rate is not getting one: `probeSampleRate` opens a real device at this
object's `SampleRate` and reports what the driver granted. Nothing is adopted from the
answer — a driver that substitutes another rate is *reported*, because the stimuli are
rendered at the requested one and a silent substitution would mis-scale every one of them.

## Amplifier gain: volts at the electrodes

`AmplifierGain` is the linear (V/V, **not** dB) gain of an external amplifier between the
electrodes and `RecorderChannels(1)`. `mabr.compute.Pipeline` divides the recorded signal
by it, in the live step and at finalization alike, so the live view, the artifact
thresholds, the metrics, and `ADC.Data` in every `.abr` are volts **at the electrodes**.
The gain applied is recorded as `Block.AmplifierGain` → `ABR_Data.ADC.AmplifierGain`.

- **The ring buffer stays in converter units**, so the timing channel, the loop-back
  self-test, and the alignment check are untouched by it.
- **Test Mode ignores it.** `recordingGain()` returns `1` under `Testing` — the samples
  are the stimulus, with no amplifier in the path — and it is what `App.onStart` hands
  the controller, never the raw property.
- **Artifact thresholds become input-referred.** A 100 mV voltage threshold with a gain of
  1000 means 100 mV at the electrodes. See
  [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]].

## Properties

All public; all persisted by `savePrefs` and carried by `toStruct`.

| Property | Default | Meaning |
|---|---|---|
| `Device` | `''` | ASIO device name. `''` = whatever `audioPlayerRecorder` opens by default |
| `SampleRate` | `mabr.Config.DefaultDACSampleRate` (192000 Hz) | Rate the device is opened at, every stimulus rendered at, and the ring clocked at. Validated by `mabr.Config.validateSampleRate` |
| `PlayerChannels` | `[1 2]` | `[DACsignal DACtiming]` output mapping |
| `RecorderChannels` | `[1 2]` | `[ADCsignal ADCtiming]` input mapping |
| `Testing` | `true` | **Test Mode**: open no device, copy the stimulus into the ring |
| `StimulationOnly` | `false` | Play only, record nothing |
| `MicChannel` | `1` | Input the calibration **microphone** is patched to |
| `AmplifierGain` | `1` | Linear gain of the external amplifier ahead of the recorder's signal input |

> 💡 **`MicChannel` is deliberately not `RecorderChannels(1)`.** Acquisition records an
> electrode; calibration records a measurement microphone. They are two patchings of one
> device, so they are two settings. Only
> [[mabr.stim.CalibrationAdapter|mabr.stim.CalibrationAdapter-Class-Reference]] reads it,
> and nothing about it can reach a `.abr`.

## Methods

| Method | What it does |
|---|---|
| `isStimulationOnly()` | Stimulation-only **as everything downstream should ask it** — `StimulationOnly && ~Testing`. Use this rather than reading the raw property |
| `recordingGain()` | The gain to divide the recording by — `1` under `Testing`, else `AmplifierGain`. Use this rather than the raw property |
| `config()` | `mabr.Config(SampleRate)` — the one place this setting becomes a Config |
| `describe()` | One-line summary for the status line and menu. Names the rate in every branch (Test Mode included), the player/recorder mapping, and the gain when it is not 1; under stimulation only it omits the recorder mapping |
| `probeSampleRate()` | `[achievedHz,ok,msg]` — briefly open a real device at **this object's** `SampleRate` and report the rate it actually granted. `ok` is `achievedHz == SampleRate`; a failure to open returns `NaN`, `false`, and the error in `msg` |
| `toStruct()` | Plain-struct snapshot of all eight properties, for the `.mabrcfg` configuration file |

### `probeSampleRate` opens the class the worker would

An `audioDeviceWriter` (with `'Driver','ASIO'` named explicitly, since it defaults to
DirectSound) under stimulation only, an `audioPlayerRecorder` otherwise. Probing
full-duplex in stimulation-only mode would fail on exactly the input-less hardware that
mode exists for. It is never called in `Testing` mode — there is no device to probe — and
it takes no argument: it probes the rate the user is about to commit, which is the point
of a **Test Device** button sitting under an editable rate picker.

On most ASIO hardware the *driver* owns the rate and MATLAB only asks, which is why the
dialog puts an **ASIO panel…** button (`asiosettings`) beside the picker.

## Static methods

| Method | What it does |
|---|---|
| `availableDevices()` | ASIO device names visible on this machine (`getAudioDevices(audioPlayerRecorder)`), or `{}`. **Never throws** — it feeds a settings dialog, not a start-up check |
| `loadPrefs()` | Restore the last session's settings from MATLAB prefs (group `MABR`, keys `AudioDevice`, `AudioSampleRate`, `AudioPlayerChannels`, `AudioRecorderChannels`, `AudioTesting`, `AudioStimulationOnly`, `AudioMicChannel`, `AudioAmplifierGain`) |
| `savePrefs(obj)` | Persist them |
| `fromStruct(s)` | Inverse of `toStruct`, forgiving of a missing or invalid field |
| `coerceGain(v,default)` | `v` as a double if it is a finite positive scalar, else `default`. Public so that anything holding a typed gain applies the same rule — `mabr.compute.Pipeline.configure` does |

`loadPrefs` and `fromStruct` follow the rule every MABR policy does: **restore whatever
validates, fall back to the default for anything that does not.** A rate is validated by
`mabr.Config.validateSampleRate`, so there is one rule about what a rate may be; channels
must be positive integers (a pair for the mappings, a scalar for the mic).

`{}` from `availableDevices` means any of: no driver installed, no device plugged in, or
no Audio Toolbox license — the dialog says so rather than the app failing to open.

## A config control, not a live one

Unlike [[mabr.ArtifactPolicy|mabr.ArtifactPolicy-Class-Reference]] and
[[mabr.FilterPolicy|mabr.FilterPolicy-Class-Reference]], which stay editable throughout a
schedule, this one **locks** for the duration (`App.configControls`). The worker's device
is already open on whatever `Start` handed it.

Between runs, though, it is editable again on the *same* controller — so
`AcqController.start` re-runs the timing loop-back self-test whenever `Device`,
`PlayerChannels`, or `RecorderChannels` have changed since the last pass
(`VerifiedAudioConfig`), and `App.ensureController` rebuilds the worker whenever
`Testing`, the sample rate, or the compute-worker preference differs from the running
controller's.

## Usage

```matlab
a = mabr.AudioSettings.loadPrefs();

names = mabr.AudioSettings.availableDevices();
if ~isempty(names), a.Device = names{1}; end

a.Testing          = false;
a.SampleRate       = 96000;     % stored at 12 kHz (decimate by 8)
a.PlayerChannels   = [1 2];     % [signal timing] out
a.RecorderChannels = [1 2];     % [signal timing] in
a.MicChannel       = 3;         % calibration mic
a.AmplifierGain    = 10000;     % a 10,000x preamp ahead of input 1

[hz,ok,msg] = a.probeSampleRate();
disp(msg)

cfg = a.config();               % mabr.Config at 96 kHz
disp(a.describe())

mabr.AudioSettings.savePrefs(a);
```

Drive stimuli with nothing recorded:

```matlab
a.Testing         = false;
a.StimulationOnly = true;       % audioDeviceWriter; one .stimlog per run
assert(a.isStimulationOnly())
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.Config|mabr.Config-Class-Reference]] — what `config()` builds, and how the analysis rate is derived
- [[mabr.ui.AudioSettingsDialog|mabr.ui.AudioSettingsDialog-Class-Reference]] — the editor, with Commit / Cancel
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — where the device and channels are carried
- [[mabr.stim.CalibrationAdapter|mabr.stim.CalibrationAdapter-Class-Reference]] — the only reader of `MicChannel`
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — where the amplifier gain is divided out
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — `verifyTimingLoop`, `alignmentCheck`, and the stimulation-only path
- [[Test Mode]], [[Special Modes]], [[Running an Experiment]], [[Troubleshooting]]
