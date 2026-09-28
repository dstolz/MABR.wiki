# `mabr.compute.MetricBuffer` Class Reference

Member-by-member reference for what the metrics worker publishes — one value per job per
condition:
[+mabr/+compute/MetricBuffer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/MetricBuffer.m).

A [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] layout; read
that page for the double-buffer discipline, and [[Compute Workers]] for the subsystem.

## Table of contents

- [Class diagram](#class-diagram)
- [Columns are a roster, identified by number](#columns-are-a-roster-identified-by-number)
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
        +zero()
        +publish(payload)
        +seq()
        +read()
    }
    class MetricBuffer {
        +Fields$
        +NumInfo$ = 8
        +MaxJobs
        +MaxConds
        +MetricBuffer(cfg, writable)
        +zero()
        #writeHalf(h, s)
        #readHalf(h)
    }

    PublishBuffer <|-- MetricBuffer
    compute_loop ..> MetricBuffer : writes (metrics role)
    ComputeEngine --> MetricBuffer : Metric, read-only
```

`$` marks a constant, `#` a protected method.

## Columns are a roster, identified by number

A row is a job slot (one per analysis window); a column is a condition. Which condition
each column is — the **roster** — does not live in the map: the metrics worker sends the
keys (and each condition's parameters) over its `DataQueue` as a `roster` message when they
change, **before** the first publish that uses them, and the map carries only the
`RosterId`. `mabr.compute.ComputeEngine.values` discards a publish whose `RosterId` does not
match the roster it holds, so a value can never be drawn against the wrong condition.

Two more words let a reader judge what it got:

- **`ReqSeq`** echoes the [[mabr.compute.RequestBuffer|mabr.compute.RequestBuffer-Class-Reference]]
  revision the values answer, so a metric just changed is not drawn under its new name with
  the old metric's numbers.
- **`Incomplete`** is a bitmask of jobs a time budget left partly unevaluated (bit
  `slot-1`); see `evaluateJobs` on [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]].

## Layout

| Field | Stored shape | Contents |
|---|---|---|
| `Info` | `[8 × 2]` | Per-half scalars, rows named by `Fields` |
| `Values` | `[2·MaxJobs × MaxConds]` | NaN = nothing to report, or not reached |
| `Counts` | `[4 × MaxConds]` | Per half, two rows: clean sweeps behind each condition, and whether it is live |

`Info` rows (`Fields`): `RosterId` 1, `NumConds` 2, `NumJobs` 3, `ReqSeq` 4,
`Incomplete` 5. Rows 6–8 are spare.

At the default sizes the file is about 41 KB.

The payload struct `publish` takes, and `read` returns:

| Field | Meaning |
|---|---|
| `RosterId` | Which roster the columns are |
| `Values` | `[nJobs × nConds]` |
| `NumSweeps` | `[1 × nConds]` clean sweeps per condition (default zeros) |
| `Live` | `[1 × nConds]` logical (default false) |
| `ReqSeq` | Request revision answered (default `0`) |
| `Incomplete` | Bitmask (default `0`) |

## Properties

| Property | Access | Value / Meaning |
|---|---|---|
| `Fields` | `Constant` | The `Info` row numbers above |
| `NumInfo` | `Constant` | `8` |
| `MaxJobs` | `SetAccess = immutable` | `Config.MaxComputeJobs` (default `8` — the number of analysis windows served at once) |
| `MaxConds` | `SetAccess = immutable` | `Config.MaxComputeConditions` (default `256`) |

Plus `File` and `Writable` from the base class. The file is `Config.computeMetricFile`
(`compute_metrics.dat` in the runtime folder).

## Methods

| Method | What it does |
|---|---|
| `MetricBuffer(cfg,writable)` | Map `cfg.computeMetricFile`. `writable` defaults to `false` |
| `zero()` | Header reset plus the per-half `Info` words |
| `publish(s)`, `seq()`, `read()` | Inherited — see [[mabr.compute.PublishBuffer\|mabr.compute.PublishBuffer-Class-Reference]] |

## Errors

| Identifier | Raised when |
|---|---|
| `mabr:compute:MetricBuffer:size` | `Values` has more than `MaxJobs` rows or `MaxConds` columns — refused, never truncated |

## Usage

```matlab
cfg = mabr.Config;
w = mabr.compute.MetricBuffer(cfg, true);
r = mabr.compute.MetricBuffer(cfg, false);
w.zero();

V = rand(cfg.MaxComputeJobs, 5);
w.publish(struct('RosterId',4,'Values',V,'ReqSeq',2,'Incomplete',0));

[Q, sq] = r.read();
row = Q.Values(3,:);          % slot 3's metric over the five conditions
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] — the base class
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — `values(slot)`, the reader, and the roster
- [[mabr.compute.ConditionStore|mabr.compute.ConditionStore-Class-Reference]] — `roster(C)`, what a column index means
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — where the values are drawn
