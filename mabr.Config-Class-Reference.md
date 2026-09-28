# `mabr.Config` Class Reference

Member-by-member reference for the constants, the sample rates, and the runtime paths
every other part of MABR reads:
[+mabr/Config.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/Config.m).

This page is the class card. For what the numbers mean in practice, read
[[Installation]] and [[Acquisition Engine]]; for the setting the device rate comes from,
see [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [A value object with one immutable setting](#a-value-object-with-one-immutable-setting)
- [The analysis rate is derived, not chosen](#the-analysis-rate-is-derived-not-chosen)
- [Constant properties](#constant-properties)
- [Immutable properties](#immutable-properties)
- [Dependent properties](#dependent-properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Error identifiers](#error-identifiers)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one; `<<value>>` a value class (every holder has
its own copy). `DACSampleRate` is the one instance property, and it is immutable.

```mermaid
classDiagram
    class Config {
        <<value>>
        +DefaultDACSampleRate$ = 192000
        +ADCTargetRate$ = 12000
        +SupportedSampleRates$
        +frameLength$ = 1024
        +maxInputBufferLength$ = 2^26
        +MaxComputeSamples$ = 2048
        +MaxComputeConditions$ = 256
        +MaxComputeJobs$ = 8
        +SoftwareVersion$
        +DataVersion$
        +RequiredToolboxes$
        +DACSampleRate = 192000
        +ADCSampleRate
        +decimationFactor
        +runtimePath
        +errorLogPath
        +signalBufferFile
        +timingBufferFile
        +headerFile
        +computeLiveFile
        +computeMetricFile
        +computeRequestFile
        +Config(dacSampleRate)
        +verifyToolboxes(doError)
        +root()$
        +runtimeDir()$
        +errorLogDir()$
        +validateSampleRate(fs)$
        +decimationFor(dacSampleRate)$
        +adcRateFor(dacSampleRate)$
        +describeRate(dacSampleRate)$
        +rateText(fs)$
        +version_ge(haveStr, needNum)$
        #version_key(vstr)$
    }

    AudioSettings ..> Config : config() builds Config(SampleRate)
    Config <.. App : holds a copy, rebuilt on a rate change
    Config <.. AcqController : captured at construction
    Config <.. Engine : holds a copy
    Config <.. RingBuffer : sizes and paths
    Config <.. PublishBuffer : compute_* paths and Max* sizes
    Config <.. compute_loop : Config(fs) from Cmd.Configure
    Config <.. StimulusSet : required DAC rate
    Config <.. Schedule : frameLength, buffer cap

    note for Config "NOT a handle class. NOT a superclass of anything."
```

## A value object with one immutable setting

`mabr.Config` is a plain **value** object, and deliberately **not** a superclass — unlike
the legacy `abr.Universal` that it replaced. Nothing inherits from it; the app, the
controller, the engine and the workers each hold a copy.

Almost everything on it is `Constant` or `Dependent`. The one exception is
`DACSampleRate`: `mabr.Config(fs)` builds a Config at a device rate other than the
192 kHz default, and the property is **`SetAccess = immutable`**. A Config is something
half the toolbox keeps a copy of, so changing a rig's rate means *building a new one and
handing it out* — never mutating one copy while the rest go on believing another clock.
That is exactly what `mabr.ui.App.applySampleRate` does (and why `ensureController` then
rebuilds the controller, which captured its Config at construction).

The rate itself is a **setting** and lives in `mabr.AudioSettings.SampleRate`;
`AudioSettings.config()` is the single place it becomes a Config. A compute worker builds
its own `mabr.Config(fs)` from the rate in `Cmd.Configure`, and steps nothing before one
arrives.

## The analysis rate is derived, not chosen

`mabr.metrics.extract_sweeps` windows the ring buffer with a colon **stride**, and
finalization resamples by `1:df` — neither can take a fraction. So the analysis/storage
rate can only ever be the DAC rate divided by a whole number, and `decimationFor` picks the
whole number that lands closest to `ADCTargetRate`:

| DAC rate | `decimationFactor` | `ADCSampleRate` |
|---|---|---|
| 192 kHz | 16 | 12 kHz |
| 96 kHz | 8 | 12 kHz |
| 48 kHz | 4 | 12 kHz |
| 44.1 kHz | 4 | 11.025 kHz |
| 384 kHz | 32 | 12 kHz |

The 44.1 kHz family lands on 11.025 kHz — an honest rate a stride can actually reach,
rather than a round number it cannot.

## Constant properties

### Hardware and streaming

| Property | Value | Role |
|---|---|---|
| `DefaultDACSampleRate` | `192000` Hz | The rate a rig runs at unless `mabr.AudioSettings` says otherwise — and the rate every saved bank, pref and `.mabrcfg` predating the setting is read back at |
| `ADCTargetRate` | `12000` Hz | What `ADCSampleRate` aims for. Reached exactly only when the DAC rate is a whole multiple of it. Also the floor `validateSampleRate` enforces |
| `SupportedSampleRates` | `[44100 48000 88200 96000 176400 192000 384000]` | What `mabr.ui.AudioSettingsDialog`'s rate picker offers. **Not a restriction** — the picker is editable, and any rate the device grants is allowed |
| `frameLength` | `1024` samples | Samples per play/record frame. Also the command-poll granularity: the worker checks for `Pause`/`Stop`/`Kill` once per frame, so a command takes effect within ≈5.3 ms at 192 kHz |
| `maxInputBufferLength` | `2^26` samples | Ring-buffer length — about 5.8 minutes at 192 kHz. `mabr.stim.Schedule` refuses a run longer than this (`mabr:stim:Schedule:tooLong`) *before* building anything |

### Compute-worker publish buffers

The sizes of the memory-mapped buffers the [[Compute Workers]] publish through
(`mabr.compute.LiveBuffer`, `MetricBuffer`, `RequestBuffer`). A window or a run over these
is **refused with an error, never truncated**.

| Property | Value | Bounds |
|---|---|---|
| `MaxComputeSamples` | `2048` | The largest sweep, baseline + response, at the ADC rate (~85 ms at 12 kHz) |
| `MaxComputeConditions` | `256` | The largest run or condition roster |
| `MaxComputeJobs` | `8` | Analysis windows a metrics worker serves at once — one slot per `mabr.ui.MetricPlot` |

### Release metadata

| Property | Value |
|---|---|
| `SoftwareVersion` | `'23A'` |
| `DataVersion` | `'22A'` — keep matched to the `ABR_Data` struct the offline pipeline reads |
| `Author` / `AuthorEmail` | `'Daniel Stolzberg'` / `'dstolz@umd.edu'` |
| `GithubRepository` | `https://github.com/dstolz/MABR` |

### `RequiredToolboxes`

An *N*×2 cell of `{name, minimumVersion}`, checked by `verifyToolboxes`.

| Toolbox | Minimum | Why that floor |
|---|---|---|
| MATLAB | 9.11 (R2021b) | `mabr.ui.App` puts a `uitoolbar` on a `uifigure`, supported only from R2021b. Below it the GUI errors while building rather than degrading. (Everything outside `+ui` is constrained to 9.7/R2019b by `arguments` blocks) |
| Signal Processing Toolbox | 8.1 | `designfilt`, `filtfilt`, `resample` |
| Audio Toolbox | 1.5 | `audioPlayerRecorder` / `audioDeviceWriter` (ASIO) |
| DSP System Toolbox | 9.1 | streaming support |
| Parallel Computing Toolbox | 6.13 | **New with the rewrite** — the acquisition engine (and the optional compute workers) run on parallel-pool workers |

## Immutable properties

| Property | Default | Meaning |
|---|---|---|
| `DACSampleRate` | `192000` Hz (assigned from `DefaultDACSampleRate` by the constructor) | Playback **and** full-duplex record rate — the rate the ASIO device is opened at and every stimulus must already be rendered at. Set once, by `Config(fs)`; set it through `mabr.AudioSettings.SampleRate`, not here |

## Dependent properties

| Property | Value |
|---|---|
| `ADCSampleRate` | `DACSampleRate / decimationFactor` — the decimated storage/analysis rate. **Derived** |
| `decimationFactor` | `decimationFor(DACSampleRate)` — the integer stride (16 at 192 kHz) |
| `runtimePath` | the `.runtime_data/` folder (created if missing) |
| `errorLogPath` | the `.error_logs/` folder (created if missing) |
| `signalBufferFile` | `.runtime_data/ring_signal.dat` |
| `timingBufferFile` | `.runtime_data/ring_timing.dat` |
| `headerFile` | `.runtime_data/ring_header.dat` |
| `computeLiveFile` | `.runtime_data/compute_live.dat` — DSP worker → client live statistics |
| `computeMetricFile` | `.runtime_data/compute_metrics.dat` — metrics worker → client values |
| `computeRequestFile` | `.runtime_data/compute_requests.dat` — client → both compute workers |

The three `ring_*.dat` files are the acquisition ring buffer (see
[[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]]); the three `compute_*.dat`
files are the publish buffers (see
[[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]]). None of the
paths depends on the rate, so every process derives identical paths without a handshake.

## Methods

| Method | What it does |
|---|---|
| `Config(dacSampleRate)` | Touches the runtime and error-log directories so they exist before anything memory-maps into them, then sets `DACSampleRate` from `dacSampleRate` (default `DefaultDACSampleRate`) through `validateSampleRate` |
| `verifyToolboxes(doError)` | True when every required toolbox is installed at a sufficient version. With `doError` (default `true`) and something missing, throws `mabr:Config:missingToolboxes` listing them instead |

## Static methods

No object needed.

| Method | What it does |
|---|---|
| `root()` | Repository root — the folder containing `+mabr` and `MABR.m` |
| `runtimeDir()` | `.runtime_data`, created if missing |
| `errorLogDir()` | `.error_logs`, created if missing — the folder granary writes the daily log into (`mabr.log.configure` points it here) |
| `validateSampleRate(fs)` | Returns `fs` as a double, or throws. Accepts **any** positive finite real scalar at or above `ADCTargetRate` — deliberately not only `SupportedSampleRates`, since an ASIO box may run at a rate nobody listed |
| `decimationFor(dacSampleRate)` | The integer stride taking a candidate DAC rate closest to `ADCTargetRate`: `max(1, round(fs/12000))` |
| `adcRateFor(dacSampleRate)` | The ADC rate that stride yields |
| `describeRate(dacSampleRate)` | One line for a settings dialog, e.g. `'192 kHz out · 12 kHz stored (decimate 16x)'` |
| `rateText(fs)` | kHz with just enough decimals to stay exact — `'192'`, `'44.1'`, `'11.025'` |
| `version_ge(haveStr,needNum)` | Compare a MATLAB version string (`'9.13'`) against a required number (`9.1`) |

`version_ge` treats the decimal as a **zero-padded minor component**, so `9.12 > 9.5`.
A plain numeric comparison would get that backwards and quietly report R2022a as older
than R2018b.

## Error identifiers

| Identifier | Raised by | When |
|---|---|---|
| `mabr:Config:badSampleRate` | `validateSampleRate` (and so `Config(fs)`) | Not a positive, finite, real scalar |
| `mabr:Config:sampleRateTooLow` | `validateSampleRate` | Below `ADCTargetRate` — there would be nothing left to decimate, and the analysis band collapses |
| `mabr:Config:missingToolboxes` | `verifyToolboxes` | A required toolbox is absent or too old |

## Usage

```matlab
cfg = mabr.Config;                     % 192 kHz
cfg.verifyToolboxes();                 % throws with a list if anything is missing

fprintf('%g Hz out, %g Hz stored (÷%d)\n', ...
    cfg.DACSampleRate, cfg.ADCSampleRate, cfg.decimationFactor);

secs = cfg.maxInputBufferLength / cfg.DACSampleRate;   % longest possible run

cfg96 = mabr.Config(96000);            % a new Config -- never mutate one
disp(mabr.Config.describeRate(44100))  % '44.1 kHz out · 11.025 kHz stored (decimate 4x)'

% The usual route: from the rig's setting
cfg = mabr.AudioSettings.loadPrefs().config();
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.AudioSettings|mabr.AudioSettings-Class-Reference]] — `SampleRate`, and `config()`, the one place it becomes a Config
- [[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]] — what `maxInputBufferLength` sizes
- [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] — what the `compute_*` paths and `Max*` sizes describe
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — `applySampleRate`, which rebuilds the Config on a rate change
- [[Installation]] — the toolbox list in context
- [[Acquisition Engine]] — where `frameLength` sets the command latency
- [[Compute Workers]] — the publish buffers
