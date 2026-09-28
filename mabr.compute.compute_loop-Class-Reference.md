# `mabr.compute.compute_loop` and `evaluateJobs` Function Reference

Reference for the two package functions behind the compute workers: the worker loop
itself,
[+mabr/+compute/compute_loop.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/compute_loop.m),
and the metric evaluation loop it shares with the analysis window,
[+mabr/+compute/evaluateJobs.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/evaluateJobs.m).

Read [[Compute Workers]] first.

## Table of contents

- [Overview diagram](#overview-diagram)
- [`compute_loop(rootPath,resultQueue,role)`](#compute_looprootpathresultqueuerole)
- [One function, two roles](#one-function-two-roles)
- [The loop](#the-loop)
- [Message shapes](#message-shapes)
- [The metrics cycle](#the-metrics-cycle)
- [`evaluateJobs(C,jobs,budget)`](#evaluatejobscjobsbudget)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Overview diagram

```mermaid
classDiagram
    class compute_loop {
        <<function>>
        +compute_loop(rootPath, resultQueue, role)
        #metric_cycle(...)
        #build_jobs(jobs, custom, catalog, nSlots)
        #cycle_due(pipe, run, isDSP)
        #send_state(q, state)
        #send_error(q, id, msg)
    }
    class evaluateJobs {
        <<function>>
        +evaluateJobs(C, jobs, budget)
    }

    ComputeEngine ..> compute_loop : parfeval, role dsp / metrics
    compute_loop --> Pipeline : one per worker
    compute_loop ..> RequestBuffer : reads
    compute_loop ..> LiveBuffer : writes (dsp)
    compute_loop ..> MetricBuffer : writes (metrics)
    compute_loop ..> RingBuffer : reads
    compute_loop ..> ConditionStore : metrics table
    compute_loop ..> evaluateJobs : metrics cycle
    MetricPlot ..> evaluateJobs : in-process evaluation
```

`#` marks a local (file-private) function.

## `compute_loop(rootPath,resultQueue,role)`

Runs **on a parpool worker**, launched with `parfeval` by
[[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]], and runs until
`Kill`. Returns nothing.

| Argument | Meaning |
|---|---|
| `rootPath` | `mabr.Config.root`, added to the worker's path if it is a folder |
| `resultQueue` | The client's `parallel.pool.DataQueue` — handshake, state, error and role-specific replies |
| `role` | `'dsp'` or `'metrics'` (case-insensitive) |

It is shaped exactly like [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]]: a
handshake that hands back a `PollableDataQueue` for commands, state and error reports on
the result queue, and bulk data through memory-mapped files.

## One function, two roles

| | `'dsp'` | `'metrics'` |
|---|---|---|
| Launched | with the `ComputeEngine` | lazily, by the first analysis window |
| Priority (set by the client) | `below normal` | `idle` |
| Cycles | every `LivePeriod` (0.05 s), **only while a run is in progress** | every `MetricPeriod` (1 s), **whenever configured** — a metric can change between runs, and the finalized conditions are there to evaluate it over |
| Each cycle | `Pipeline.step` over the ring, publish to `LiveBuffer` | step its **own** pipeline, build the condition table, evaluate the requested metrics, publish to `MetricBuffer` |
| Also | `Finalize` → the finalization DSP, replied as a `'finalized'` message | keeps the session's condition table; runs user-supplied metric functions |

The metrics worker needs its own pipeline because the online metrics need the **sweep
matrix**, which the live surface deliberately does not carry. It is also the process
user-supplied metric functions run in, so a hung one costs the analysis windows and
nothing else.

Both read the client's `RequestBuffer` and the acquisition ring buffer read-only; **neither
talks to the other**. Because both derive from the same ring bytes under the same
`Configure`, their sweeps and verdicts agree by construction.

> 🔑 **The sample rate is not optional.** At start-up the worker builds a `mabr.Config`
> only for the paths and buffer sizes. It builds the one it computes with from the rate in
> `Configure` — needed for the decimation stride and the filter design — and **nothing is
> stepped before one arrives**. A `Configure` with a different rate replaces the pipeline
> (re-attaching the run in progress, if any); one at the same rate reconfigures it.

## The loop

```mermaid
flowchart TD
    A([start]) --> H["handshake: cmdQueue, pid, role"]
    H --> M["map RequestBuffer (read), LiveBuffer or MetricBuffer (write, zeroed), RingBuffer (read)"]
    M --> I["state Idle"]
    I --> P{"poll command queue<br/>(≤ 0.1 s)"}
    P -->|command| D["dispatch; continue<br/>(drain before any cycle)"]
    D --> P
    P -->|none| R{"RequestBuffer Seq moved?"}
    R -->|yes| RR["adopt periods and job table"]
    R -->|no| C
    RR --> C{"cycle due and period elapsed?"}
    C -->|no| P
    C -->|dsp| S["step; emptyStats if no sweep;<br/>stamp ReqSeq; publish"]
    C -->|metrics| MC["metric_cycle"]
    S --> P
    MC --> P
    P -->|Kill| X(["state Idle; exit"])
```

- Commands are **drained before a cycle** runs, so a `Configure` sent just before a tick
  is in force for that tick.
- `RunStart` resets the cycle clock, so the first cycle of a run happens at once.
- **A worker publishes on every cycle of a run, sweeps or none.** The DSP worker publishes
  `Pipeline.emptyStats(runId)` when there is no complete sweep yet. That heartbeat is what
  lets the client's watchdog tell "alive with nothing to say" from "hung" by the `Seq`
  moving.
- An error anywhere in the loop is sent as an `'error'` message, logged with its stack, and
  ends the loop (which then reports `Idle`). A `Finalize` that fails is **not** such an
  error: the reply carries the message in `.error` and the loop carries on.

## Message shapes

**Client → worker:** `struct('cmd',mabr.compute.Cmd,'data',payload)` — see
[[mabr.compute.Cmd|mabr.compute.Cmd-Class-Reference]] for every payload.

**Worker → client:** `struct('type',…)`:

| `type` | Fields | Role |
|---|---|---|
| `handshake` | `cmdQueue`, `pid`, `role` | both |
| `state` | `state` (a [[mabr.compute.State\|mabr.compute.State-Class-Reference]]) | both |
| `error` | `identifier`, `message` | both |
| `roster` | `id`, `keys`, `params` | metrics |
| `finalized` | `runId`, `result` (`Pipeline.finalize`'s struct, or `[]`), `error` (`''` on success) | dsp |

## The metrics cycle

One pass of the metrics worker (the local `metric_cycle`):

1. If a run is in progress, step the pipeline and turn its `sweeps()` into **live
   conditions** (`ConditionStore.fromLive`, placed with the bank `Meta` from `RunStart`).
2. Overlay them on the finalized table (`ConditionStore.conditions`).
3. If the roster — the condition keys in table order — changed, bump the roster id and send
   a `roster` message **before** publishing values that use it, so the client has the keys
   (and each condition's parameters) by the time it reads a publish carrying the new id.
4. Turn the request table into jobs (`build_jobs`): a row with `Active <= 0`, an unknown
   `MetricIdx`, or `RequestBuffer.Custom` with no function pushed yet is skipped; catalog
   entries take their `Fcn` and `Name` from `mabr.metrics.online.catalog`; a window with
   `WinHi <= WinLo` means the whole sweep.
5. `evaluateJobs(C, jobs, MetricPeriod)` — **time-boxed** to one period — and publish
   `Values`, `NumSweeps`, `Live`, `ReqSeq`, and `Incomplete` (bit `slot-1` set for each
   slot the budget cut short).

## `evaluateJobs(C,jobs,budget)`

```matlab
[vals,errs,done] = mabr.compute.evaluateJobs(C,jobs)
[vals,errs,done] = mabr.compute.evaluateJobs(C,jobs,budget)
```

For every job and every condition, one number. This is the loop
`mabr.ui.MetricPlot.computeValues` used to run for its one metric, lifted out so the window
and the metrics worker evaluate a metric **by the same steps**.

| Argument / output | Meaning |
|---|---|
| `C` | A condition table ([[mabr.compute.ConditionStore\|mabr.compute.ConditionStore-Class-Reference]]) |
| `jobs` | Struct array, one metric each: `.Fcn` (`v = Fcn(ctx)`), `.Window` (`[t0 t1]` ms, or `[]` for all), `.Name` (for the error report) |
| `budget` | Seconds; stop **starting** new cells once elapsed. Default `Inf` — every cell is evaluated |
| `vals` | `[nJobs × nConds]` double. NaN wherever there is nothing to report: no sweeps yet, a metric that threw, a result that was not one scalar, or a cell not reached |
| `errs` | `{nJobs × 1}` — `''`, or the message of the first error the job raised this pass |
| `done` | `[nJobs × nConds]` logical, `false` for cells the budget left unevaluated — so a caller can tell "not reached" from "NaN is the honest answer" |

Per cell: the context is built by `mabr.metrics.online.context` from the condition's clean
sweeps, time base and rate, with an `info` of `Window`, `Label`, `ID` (the key), `Params`,
`NumTotal`, `NumArtifacts` and `Live`; the function is called **once**; and the result is
accepted only if it is **one numeric or logical scalar**.

Two decisions in it:

- **A metric that throws costs its own point, not the pass.** The error is caught, the
  cell stays NaN, and the first message is returned for the caller to decide how often to
  say so.
- **The budget is checked between cells, conditions outermost.** A slow-but-finite metric
  over eighty conditions publishes the conditions it finished rather than holding the whole
  pass. It cannot interrupt a cell already running — a metric that never returns is the
  watchdog's problem, which is exactly why user code runs in its own process.

## Errors

| Identifier | Raised by |
|---|---|
| `mabr:compute:compute_loop:role` | `compute_loop` with a role other than `'dsp'` / `'metrics'` |
| `mabr:compute:compute_loop:notConfigured` | A `Finalize` before any `Configure`; caught, and returned in the reply's `.error` |

## Usage

`compute_loop` is not called directly; `ComputeEngine` launches it:

```matlab
f = parfeval(pool, @mabr.compute.compute_loop, 0, mabr.Config.root, queue, 'dsp');
```

`evaluateJobs` is an ordinary function and can be called anywhere a condition table
exists:

```matlab
cat  = mabr.metrics.online.catalog();
jobs = struct('Name',{cat(1).Name}, 'Fcn',{cat(1).Fcn}, 'Window',{[1 8]});

C = mabr.compute.ConditionStore.conditions(finalized, live);
[vals, errs, done] = mabr.compute.evaluateJobs(C, jobs, 0.5);   % half-second budget
if ~isempty(errs{1}), warning('%s: %s', jobs(1).Name, errs{1}); end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the client that launches and watches it
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — what each worker steps
- [[mabr.compute.Cmd|mabr.compute.Cmd-Class-Reference]], [[mabr.compute.State|mabr.compute.State-Class-Reference]] — the protocol
- [[mabr.compute.LiveBuffer|mabr.compute.LiveBuffer-Class-Reference]], [[mabr.compute.MetricBuffer|mabr.compute.MetricBuffer-Class-Reference]], [[mabr.compute.RequestBuffer|mabr.compute.RequestBuffer-Class-Reference]] — the three memory maps
- [[mabr.compute.ConditionStore|mabr.compute.ConditionStore-Class-Reference]] — the table `evaluateJobs` runs over
- [[mabr.metrics.online|mabr.metrics.online-Class-Reference]] — `context` and `catalog`, the metric contract
- [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] — the acquisition worker's loop, the same shape
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — evaluates in-process with the same function
- [[Extending MABR]] — writing a custom metric
