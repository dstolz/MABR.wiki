# `mabr.compute.RequestBuffer` Class Reference

Member-by-member reference for what the client asks of the compute workers — the two
cadences and the job table:
[+mabr/+compute/RequestBuffer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/RequestBuffer.m).

A [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] layout, and the
only one written by the client. Read [[Compute Workers]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [One writer, two readers](#one-writer-two-readers)
- [Layout](#layout)
- [Properties](#properties)
- [Methods](#methods)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    class PublishBuffer {
        <<abstract handle>>
        +zero()
        +publish(payload)
        +seq()
        +read()
    }
    class RequestBuffer {
        +Fields$
        +NumInfo$ = 8
        +Custom$ = -1
        +MaxJobs
        +RequestBuffer(cfg, writable)
        +zero()
        #writeHalf(h, s)
        #readHalf(h)
    }

    PublishBuffer <|-- RequestBuffer
    ComputeEngine --> RequestBuffer : Requests, writable
    compute_loop ..> RequestBuffer : reads (both roles)
```

`$` marks a constant, `#` a protected method.

## One writer, two readers

Written by [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]], read
by **both** workers. The fields are disjoint in use — the DSP worker needs only the live
period — so one file with one writer serves both.

Requests change on a mouse click, not on a clock, but a worker that saw a torn table would
run the wrong metric for a cycle, so this uses the same double-buffer discipline as the
result buffers rather than a lighter scheme of its own.

> 🔑 **`Seq` doubles as the request revision.** A worker adopts a table when `Seq` differs
> from the last one it took, and echoes it back in its publishes as `ReqSeq`, so a reader
> can tell which request a value answers. That is what `ComputeEngine.values().Current`
> compares.

A custom metric's **function handle** cannot live in a memory map. It travels over the
metrics worker's queue as `mabr.compute.Cmd.SetCustomMetric`; the job row here says only
that the slot's metric is `Custom`.

## Layout

| Field | Stored shape | Contents |
|---|---|---|
| `Info` | `[8 × 2]` | `LivePeriod` (row 1), `MetricPeriod` (row 2), `NumJobs` (row 3); rows 4–8 spare |
| `Jobs` | `[2·MaxJobs × 4]` | Per slot: `Active`, `MetricIdx`, `WinLo`, `WinHi` (ms) |

`MetricIdx` indexes `mabr.metrics.online.catalog`; `Custom` (`-1`) means a user-supplied
function pushed over the queue. A row with `Active <= 0` is inactive. A window with
`WinHi <= WinLo` (e.g. `[0 0]`) means the whole sweep.

The payload struct is `LivePeriod`, `MetricPeriod` (s), and `Jobs` `[MaxJobs × 4]`. A
worker ignores a period that is not positive and keeps its own default (0.05 s DSP, 1 s
metrics).

## Properties

| Property | Access | Value / Meaning |
|---|---|---|
| `Fields` | `Constant` | `struct('LivePeriod',1,'MetricPeriod',2,'NumJobs',3)` |
| `NumInfo` | `Constant` | `8` |
| `Custom` | `Constant` | `-1` — the `MetricIdx` of a user-supplied metric |
| `MaxJobs` | `SetAccess = immutable` | `Config.MaxComputeJobs` (default `8`) |

Plus `File` and `Writable` from the base class. The file is `Config.computeRequestFile`
(`compute_requests.dat` in the runtime folder).

## Methods

| Method | What it does |
|---|---|
| `RequestBuffer(cfg,writable)` | Map `cfg.computeRequestFile`. `writable` defaults to `false`; `ComputeEngine` opens it writable and zeroes it before any worker launches |
| `zero()` | Header reset plus the per-half `Info` words |
| `publish(s)`, `seq()`, `read()` | Inherited — see [[mabr.compute.PublishBuffer\|mabr.compute.PublishBuffer-Class-Reference]] |

## Usage

You normally drive this through `ComputeEngine.setJob` / `setSlotPeriod` / `setPeriods`.
Directly:

```matlab
cfg = mabr.Config;
q = mabr.compute.RequestBuffer(cfg, true);
q.zero();

J = zeros(cfg.MaxComputeJobs, 4);
J(3,:) = [1 2 0 10];                       % slot 3: catalog metric 2 over 0-10 ms
J(4,:) = [1 mabr.compute.RequestBuffer.Custom 1 8];
q.publish(struct('LivePeriod',0.05,'MetricPeriod',0.5,'Jobs',J));
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] — the base class
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the writer
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — the readers, and how a job row becomes an `evaluateJobs` job
- [[mabr.metrics.online|mabr.metrics.online-Class-Reference]] — the catalog `MetricIdx` indexes
