# `mabr.compute.LiveBuffer` Class Reference

Member-by-member reference for what the DSP worker publishes twenty times a second — the
statistics of the run in progress:
[+mabr/+compute/LiveBuffer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/LiveBuffer.m).

A [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] layout; read
that page for the double-buffer discipline, and [[Compute Workers]] for the subsystem.

## Table of contents

- [Class diagram](#class-diagram)
- [`read()` returns `Pipeline.step`'s struct](#read-returns-pipelinesteps-struct)
- [Layout](#layout)
- [Properties](#properties)
- [Methods](#methods)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class PublishBuffer {
        <<abstract handle>>
        +File
        +Writable
        +zero()
        +publish(payload)
        +seq()
        +read()
    }
    class LiveBuffer {
        +Fields$
        +NumInfo$ = 16
        +MaxSamples
        +MaxConds
        +LiveBuffer(cfg, writable)
        +zero()
        #writeHalf(h, s)
        #readHalf(h)
    }

    PublishBuffer <|-- LiveBuffer
    compute_loop ..> LiveBuffer : writes (dsp role)
    ComputeEngine --> LiveBuffer : Live, read-only
    LiveBuffer ..> Pipeline : payload = step() struct
```

`$` marks a constant, `#` a protected method.

## `read()` returns `Pipeline.step`'s struct

`read()` returns exactly the struct
[[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]]`.step` returns (plus
`ReqSeq`, the request revision the worker was running under). That is what lets
`mabr.ui.AcqController`'s live tick be the same code whether the numbers came from the DSP
worker or from its own pipeline, and what `verify_compute_worker` round-trips field by
field.

It carries **sufficient statistics, never sweeps**: the latest sweep, the correlation, the
counts, and per condition the mean, SD and counts. At 16 conditions and a 20 ms window a
publish writes about 60 KB into a file of about 17 MB; readers slice rows and never read
the file.

The worker publishes on every cycle of a run, sweeps or none — with nothing yet, it
publishes `Pipeline.emptyStats(runId)` — so the client's watchdog sees a heartbeat. A
heartbeat reads back as a struct with `NumSweeps = 0`, not as nothing.

## Layout

Every field carries both halves.

| Field | Stored shape | Contents |
|---|---|---|
| `Info` | `[16 × 2]` | Per-half scalars, rows named by `Fields` |
| `TimeBase` | `[MaxSamples × 2]` | `Time`, s re onset |
| `Latest` | `[MaxSamples × 2]` | The most recent filtered sweep |
| `Mean`, `SD` | `[2·MaxConds × MaxSamples]` | Per condition |
| `CondCounts` | `[2·MaxConds × 3]` | Clean, total, rejected |
| `Stimuli` | `[2·MaxConds × 1]` | The stimulus index each row describes |

`Info` rows (`Fields`): `RunId` 1, `NumConds` 2, `NumSamples` 3, `ReqSeq` 4,
`LatestBad` 5, `Corr` 6, `NumSweeps` 7, `NumClean` 8, `NumArtifacts` 9, `LatestStim` 10.
Rows 11–16 are spare.

## Properties

| Property | Access | Value / Meaning |
|---|---|---|
| `Fields` | `Constant` | The struct of `Info` row numbers above — named once rather than numbered at every use |
| `NumInfo` | `Constant` | `16` |
| `MaxSamples` | `SetAccess = immutable` | `Config.MaxComputeSamples` (default `2048`, ~85 ms of baseline + response at 12 kHz) |
| `MaxConds` | `SetAccess = immutable` | `Config.MaxComputeConditions` (default `256`) |

Plus `File` and `Writable` from the base class. The file is `Config.computeLiveFile`
(`compute_live.dat` in the runtime folder, beside the ring-buffer files).

## Methods

| Method | What it does |
|---|---|
| `LiveBuffer(cfg,writable)` | Map `cfg.computeLiveFile` at the size `cfg` implies. `writable` defaults to `false` |
| `zero()` | The base class's header reset **and** the per-half `Info` words, so a fresh worker cannot leave a previous session's last publish readable |
| `publish(s)`, `seq()`, `read()` | Inherited — see [[mabr.compute.PublishBuffer\|mabr.compute.PublishBuffer-Class-Reference]] |

`readHalf` returns `[]` for a half whose header is out of range (torn) or that was never
published (`NumSamples = 0` and `RunId = 0`).

## Errors

A window or run larger than the buffer is **refused, never truncated**:

| Identifier | Raised when |
|---|---|
| `mabr:compute:LiveBuffer:samples` | A sweep has more than `MaxSamples` samples |
| `mabr:compute:LiveBuffer:conditions` | A run has more than `MaxConds` conditions |

## Usage

```matlab
cfg = mabr.Config;
w = mabr.compute.LiveBuffer(cfg, true);    % the DSP worker's side
r = mabr.compute.LiveBuffer(cfg, false);   % the client's side
w.zero();

w.publish(mabr.compute.Pipeline.emptyStats(7));   % a heartbeat

last = -1;
if r.seq() ~= last
    [P, last] = r.read();                  % [] if torn: try again next poll
end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] — the base class and its discipline
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — the struct this carries
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — `live()`, the reader
- [[mabr.ui.LivePlot|mabr.ui.LivePlot-Class-Reference]] — `updateStats`, where it ends up
