# `mabr.ui.AudioSettingsDialog` Function Reference

Reference for the modal editor behind **Settings ▸ Audio Device (ASIO)…**, which covers Test
Mode, stimulation only, the ASIO device, the channel mapping, the amplifier gain and the
sample rate:
[+mabr/+ui/AudioSettingsDialog.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bui/AudioSettingsDialog.m).

It is a **function**, not a class: it builds a modal `uifigure` over a `mabr.AudioSettings`,
blocks in `uiwait`, and returns the last settings you committed. For the two modes it
switches, read [[Test Mode]] and [[Special Modes]] first.

## Table of contents

- [Diagram](#diagram)
- [Signature](#signature)
- [Commit is not OK](#commit-is-not-ok)
- [What greys out, and why](#what-greys-out-and-why)
- [The sample rate](#the-sample-rate)
- [Controls](#controls)
- [Usage](#usage)
- [See also](#see-also)

## Diagram

The dialog's nested callbacks and what it talks to. `#` marks a nested (private) function.

```mermaid
classDiagram
    class AudioSettingsDialog {
        <<function>>
        +settings = AudioSettingsDialog(settings0, cfg, applyFcn)
        #readControls()
        #readRate()
        #syncTestingEnable()
        #syncCommitEnable()
        #refreshRateNote()
        #onRateChanged()
        #onRefresh()
        #onAsioPanel()
        #onProbe()
        #onCommit()
        #onCancel()
    }

    AudioSettingsDialog --> AudioSettings : edits; availableDevices, probeSampleRate
    AudioSettingsDialog ..> Config : SupportedSampleRates, validateSampleRate, decimationFor
    AudioSettingsDialog ..> wikiLink : "What Test Mode proves"
    AudioSettingsDialog ..> WindowPos : restore / remember 'AudioSettingsDialog'
    App --> AudioSettingsDialog : onAudioSettings, applyFcn = applyAudioSettings
```

```mermaid
stateDiagram-v2
    [*] --> Clean : open (committed = readControls())
    Clean --> Dirty : edit
    Dirty --> Clean : Commit (applyFcn succeeds)
    Dirty --> Dirty : Commit (applyFcn throws — edit stays uncommitted)
    Dirty --> Clean : edit back to the committed values
    Clean --> [*] : Close — returns last committed, or []
    Dirty --> [*] : Cancel — pending edit discarded
```

## Signature

```matlab
settings = mabr.ui.AudioSettingsDialog(settings0, cfg)
settings = mabr.ui.AudioSettingsDialog(settings0, cfg, applyFcn)
```

| Argument | Default | Meaning |
|---|---|---|
| `settings0` | `mabr.AudioSettings` | The settings to start from |
| `cfg` | `mabr.Config` | Used for `maxInputBufferLength`, to say how long a run the ring buffer holds at the selected rate |
| `applyFcn` | `[]` | Called as `applyFcn(settings)` on every **Commit**. `mabr.ui.App` passes `@(p) app.applyAudioSettings(p)` |

| Returns | Meaning |
|---|---|
| `settings` | The last **committed** `mabr.AudioSettings`, or `[]` if nothing was committed. A caller that passes no `applyFcn` uses this |

## Commit is not OK

The transport is **Commit / Cancel**, because the two buttons are no longer the same act:

- **Commit** reads the controls, calls `applyFcn`, and **leaves the dialog open**, so the
  consequence of a setting is visible while it can still be changed. This matters most for
  *Stimulation only*, which takes the whole Acquisition panel of the main window out of
  play. If you only saw that after closing, you would have to reopen the dialog to undo it.
- If `applyFcn` throws, the dialog shows `Could not apply: …` and the edit stays
  **uncommitted**. It does not report a success the app never had.
- On success the status row says `Committed.` and its tooltip carries
  `AudioSettings.describe()`. The row is too narrow for the full summary, and the app's own
  status line already shows it.
- `syncCommitEnable` greys Commit whenever the controls match what was last committed, and
  relabels Cancel to **Close** by the same test. Once settings are committed they have been
  applied and are not about to be undone, so "Cancel" would be misleading.

The dirty comparison is between `toStruct()` forms, against a `readControls()` snapshot taken
when the dialog opens. That snapshot is **normalized**: a `settings0` holding both mode flags
is reconciled by `readControls` first, so it does not show as a pending change the moment
the dialog opens.

## What greys out, and why

`syncTestingEnable` derives every enable in one place:

| Control | Test Mode | Stimulation only |
|---|---|---|
| Stimulation only checkbox | off (tooltip says to turn Test Mode off first) | live |
| Device, Refresh, ASIO panel… | off | live |
| Player channels | off | live |
| Recorder channels | off | off |
| Microphone | off | off |
| Amplifier gain | off | off |
| Test Device | off | live |
| **Sample rate** | **live** | live |
| Test Mode explanation and wiki link | live | live |

- **Test Mode wins.** It opens no device at all (`mabr.acq.worker_loop`'s `prepare_device`),
  which leaves nothing for stimulation only to be a mode *of*. The checkbox is greyed rather
  than cleared, and `readControls` sets `StimulationOnly = stimCheck && ~Testing`, so the two
  can never both be in force.
- **Stimulation only** opens a real output device (an `audioDeviceWriter`), so the device,
  player mapping and probe still matter. Nothing is recorded, so the input half — recorder
  channels, mic, amplifier gain — does not.
- **The mic** goes with the recorder mapping. `mabr.stim.CalibrationAdapter` refuses to run
  in Test Mode, and under stimulation only the device has no input side to measure through.
- **The explanation of Test Mode stays live.** A mode whose output looks exactly like real
  data needs its explanation beside the switch, and it is most worth reading at the moment
  the box is being ticked. That is why `mabr.ui.wikiLink` puts a *What Test Mode proves*
  link to the wiki's `Test-Mode` page right under the checkbox.

## The sample rate

The rate has the longest reach of any setting here. It is the rate the device is opened at,
and also the rate every stimulus is rendered at and the ring buffer is clocked at. That is
why it is the one control **never greyed**, Test Mode included. Committing a change is more
than a device edit: `mabr.ui.App.applyAudioSettings` rebuilds the `mabr.Config`,
regenerates the stimulus bank at the new rate where it can, and the next Start rebuilds the
worker.

- **Editable dropdown.** `mabr.Config.SupportedSampleRates` are the rates worth offering,
  not the only ones a device may run at. A rate nobody listed is added to the list rather
  than silently snapped to a listed one.
- **`readRate` never throws.** The field is mid-typing for most of the edits
  `syncCommitEnable` reads it on. An unusable entry falls back to the last value that passed
  `mabr.Config.validateSampleRate`, and `onRateChanged` puts the field back to it with a
  message.
- **The storage rate beside it is derived, not a second control**: `→ 12 kHz stored (÷16)`,
  from `Config.decimationFor`/`adcRateFor`. Sweep extraction windows with a whole-sample
  stride, so the only reachable analysis rates are the DAC rate divided by an integer, and
  `Config` picks the one closest to 12 kHz. Its tooltip gives the longest run the ring buffer
  holds at that rate.
- **Test Device** calls `AudioSettings.probeSampleRate()` at the rate *currently selected*
  and reports what the driver actually granted. Asking for a rate is not getting one, and
  Audio Toolbox offers no way to list a device's supported rates, so asking one at a time is
  the only answer. Any probe result is cleared when the rate or the mode changes, because it
  described the old rate.
- **ASIO panel…** calls `asiosettings(Device)` (or `asiosettings()` for the system default).
  On most ASIO hardware the *driver* owns the rate: set it there, then press Test Device to
  see whether the two now agree. Nothing is read back from the panel.

## Controls

| Row | Control | Sets |
|---|---|---|
| 1 | Test Mode — copy the stimulus into the acquisition buffer | `Testing` |
| 2 | Explanation + *What Test Mode proves* (wiki link) | — |
| 3 | Stimulation only (no recording / no loop-back) | `StimulationOnly` |
| 4 | Device dropdown + **Refresh** | `Device`. `(system default)` (`''`) is always first, since `getAudioDevices` never lists it and it is the one choice guaranteed to work. A selection that drops off the list after a refresh falls back to it |
| 5 | Player ch. `signal` / `timing` | `PlayerChannels` |
| 6 | Recorder ch. `signal` / `timing` | `RecorderChannels` |
| 7 | Microphone (input channel, calibration only) | `MicChannel` |
| 8 | Amplifier gain (`× g`, linear V/V, must be > 0) | `AmplifierGain`. Recordings are divided by it, so everything shown, judged or saved is in volts at the electrodes |
| 9 | Sample rate (editable) + derived storage rate + **ASIO panel…** | `SampleRate` |
| 10 | Note on the derived rate | — |
| 11 | **Test Device** + result | — |
| 12 | *Locked while a schedule is running* | — |
| 13 | Status / validation message | — |
| 14 | **Commit** · **Cancel**/**Close** | — |

If `mabr.AudioSettings.availableDevices()` finds nothing, the status row says so on open.
The window is modal, fixed-size, and its position is remembered under `mabr.ui.WindowPos`
name `'AudioSettingsDialog'`.

The dialog itself does not lock anything. `mabr.ui.App` makes its menu item a
`configControls` entry, so it cannot be opened while a schedule runs: the worker's device is
already open on whatever `Start` handed it.

## Usage

As `mabr.ui.App` uses it — the owner applies each commit, and the return value is not needed:

```matlab
mabr.ui.AudioSettingsDialog(app.Audio, app.Config, @(p) app.applyAudioSettings(p));
```

Standalone, with no `applyFcn` — use what was last committed:

```matlab
s = mabr.ui.AudioSettingsDialog(mabr.AudioSettings.loadPrefs(), mabr.Config);
if ~isempty(s)
    mabr.AudioSettings.savePrefs(s);
    disp(s.describe())
end
```

The settings object is covered by `tests/verify_audio_settings.m`. The dialog is interactive
and has no script of its own.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — the object this edits, `probeSampleRate`, `availableDevices`
- [[mabr.Config|mabr.Config-Class-Reference]] — supported and derived rates
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — `applyAudioSettings`, and what a commit re-derives
- [[mabr.stim.CalibrationAdapter|mabr.stim.CalibrationAdapter-Class-Reference]] — the one reader of `MicChannel`
- [[mabr.ui functions|mabr.ui-Functions-Class-Reference]] — `wikiLink` and `wikiURL`
- [[Test Mode]] · [[Special Modes]] · [[Installation]]
