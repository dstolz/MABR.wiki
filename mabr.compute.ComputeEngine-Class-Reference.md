# `mabr.compute.ComputeEngine` Class Reference

Member-by-member reference for the client-side facade over the two optional compute
workers:
[+mabr/+compute/ComputeEngine.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/ComputeEngine.m).

It is shaped like [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] and plays the same
part for the compute workers that `Engine` plays for the acquisition worker. Read
[[Compute Workers]] first.

## Table of contents

- [Class diagram](#class-diagram)
- [Degradation is per role](#degradation-is-per-role)
- [The watchdog](#the-watchdog)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Private and static helpers](#private-and-static-helpers)
- [Slots: one per analysis window](#slots-one-per-analysis-window)
- [What a restarted worker is told](#what-a-restarted-worker-is-told)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member, `#` a private one.

```mermaid
classDiagram
    class ComputeEngine {
        <<handle>>
        +Config
        +Pool
        +Live
        +Metric
        +Requests
        +DSP
        +Metrics
        +Roster
        +Slots
        +Jobs
        +StalledSlots
        +SlotPeriods
        +LivePeriod = 0.05
        +MetricPeriod = 1
        +CurrentRunId = 0
        +InRun = false
        #Progress
        #LastConfigure
        #LastRunStart
        #CustomFcns
        #Conditions
        #LiveSeq
        #MetricSeq
        +ComputeEngine(cfg, progressFcn)
        +delete()
        +waitUntilReady(timeout)
        +hasDSP()
        +hasMetrics()
        +canHaveMetrics()
        +ensureMetrics()
        +kill()
        +configure(dacSampleRate, window, filters, artifacts, gain)
        +runStart(info)
        +runEnd(runId)
        +finalize(runId, seq)
        +addCondition(c)
        +clearConditions()
        +live()
        +values(slot)
        +reportStall(role, why)
        +isStalled(slot)
        +acquireSlot()
        +releaseSlot(slot)
        +setJob(slot, metricIdx, window)
        +setSlotPeriod(slot, period)
        +setCustomMetric(slot, fcn)
        +setPeriods(livePeriod, metricPeriod)
        #launch(role)
        #onMessage(role, msg)
        #replay(role)
        #watchRelaunch(role)
        #watchSilence(role, limit)
        #stall(role, why)
        #markDead(role, why)
        #newWorker(role)$
    }

    ComputeEngine "1" o-- "1" LiveBuffer : read-only
    ComputeEngine "1" o-- "1" MetricBuffer : read-only
    ComputeEngine "1" o-- "1" RequestBuffer : writable
    ComputeEngine ..> compute_loop : parfeval, role dsp / metrics
    ComputeEngine ..> Cmd : sends
    ComputeEngine ..> MessageEventData : event payload
    AcqController --> ComputeEngine : Compute, when asked for
    MetricPlot ..> ComputeEngine : acquireSlot / setJob / values
```

The three processes and what flows between them:

```mermaid
flowchart LR
    subgraph CLIENT["GUI process"]
        CE[ComputeEngine]
        RQ["RequestBuffer<br/>writable"]
    end
    subgraph DSPW["DSP worker (below normal)"]
        D["compute_loop('dsp')"]
    end
    subgraph MW["metrics worker (idle)"]
        M["compute_loop('metrics')"]
    end
    RING[("acquisition ring buffer")]

    CE -->|"PollableDataQueue<br/>Cmd + payload"| D
    CE -->|"PollableDataQueue<br/>Cmd + payload"| M
    D -->|"DataQueue: handshake, state,<br/>finalized, error"| CE
    M -->|"DataQueue: handshake, state,<br/>roster, error"| CE
    RQ -.->|cadences, job table| D
    RQ -.->|cadences, job table| M
    RING -.-> D
    RING -.-> M
    D -.->|LiveBuffer| CE
    M -.->|MetricBuffer| CE
```

## Degradation is per role

`hasDSP()` and `hasMetrics()` say whether each worker is up, and every consumer checks
before it asks: a controller whose DSP worker is absent steps its own
[[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]], an analysis window whose
metrics worker is absent evaluates in-process. **Absent** means never launched, not yet
handshaken, or declared dead by the watchdog — never merely slow.

> 🔑 **Stale is not absent.** A consumer that finds no new publish keeps its last values.
> Computing in-process the moment a worker is slow would reproduce the overload the
> workers exist to remove, at exactly the moment the machine is struggling.

Nothing here is fatal to the session either. `waitUntilReady` returns a logical rather
than throwing, and `mabr.ui.AcqController` builds this object inside a `try`: a compute
worker that fails to come up costs its acceleration, not the acquisition.

## The watchdog

There is no timer. The watchdog **rides the consumers' own polls** — `live()` from the
controller's 20 Hz tick, `values()` from each analysis window's refresh.

A worker publishes on every cycle, sweeps or none, so a `Seq` that has not moved for far
longer than its period while it should be cycling means it is wedged. Silence is judged
only **after** reading the sequence word and finding it unchanged: a run's preparation can
take seconds between `runStart` (which restarts the clock) and the first tick while the
worker heartbeats throughout, and judging before reading would call that a stall.

| Role | Judged silent after | Cycling when |
|---|---|---|
| DSP | `max(5, 20*LivePeriod)` s (5 s at the default) | a run is in progress |
| metrics | `max(10, 5*MetricPeriod)` s | always — it evaluates between runs too |

A wedged worker is `cancel`-ed and **relaunched once**. `cancel` interrupts MATLAB code,
but a hang inside a builtin or a MEX may not answer it; if the relaunched worker has not
handshaken 60 s later, or it stalls again, the role is **marked dead** for the session and
the status line says so.

When the metrics worker stalls, every custom metric is suspect — there is no telling which
one hung — so all of them are dropped from the job table before the relaunched worker reads
it, and their slots are flagged in `StalledSlots`. A window whose slot is flagged must
**not** evaluate its function in-process instead: a hang in the GUI is the one outcome the
third worker exists to prevent. The next `setJob` for the slot clears the flag.

> ⚠️ The pool is never deleted or recreated here. That would kill the acquisition worker.

## Properties

### `SetAccess = private`

| Property | Default / Type | Meaning |
|---|---|---|
| `Config` | `mabr.Config` | Paths and buffer sizes |
| `Pool` | `parallel.Pool` | `gcp('nocreate')` at construction |
| `Live` | [[mabr.compute.LiveBuffer\|mabr.compute.LiveBuffer-Class-Reference]] | Read-only view of what the DSP worker publishes |
| `Metric` | [[mabr.compute.MetricBuffer\|mabr.compute.MetricBuffer-Class-Reference]] | Read-only view of what the metrics worker publishes |
| `Requests` | [[mabr.compute.RequestBuffer\|mabr.compute.RequestBuffer-Class-Reference]] | Writable — this object holds its only pen |
| `DSP`, `Metrics` | `struct` | One worker record each: `Role`, `Future`, `Queue`, `Listener`, `CmdQueue`, `PID` (`-1` until the handshake), `State` (a `mabr.compute.State`), `Ready`, `Dead`, `Relaunched`, `LastChange` |
| `Roster` | `struct('Id',0,'Keys',{{}},'Params',{{}})` | The metrics worker's condition roster — what a published column refers to. Arrives over the queue, not the map |
| `Slots` | `logical [1 × MaxComputeJobs]` | Which job slots are taken |
| `Jobs` | `[MaxComputeJobs × 4]` | Per slot: `Active MetricIdx WinLo WinHi` (ms) |
| `StalledSlots` | `logical [1 × MaxComputeJobs]` | Slots whose custom metric was running when the metrics worker stalled |
| `SlotPeriods` | `ones(1,MaxComputeJobs)` | Each window's refresh interval (s) |
| `LivePeriod` | `0.05` s | The DSP worker's cadence |
| `MetricPeriod` | `1` s | The metrics worker's cadence — the fastest of the held slots' periods |
| `CurrentRunId` | `0` | From the last `runStart`; `live()` returns nothing published for another run |
| `InRun` | `false` | Between `runStart` and `runEnd` |

### Private

`Progress` (status sink, `@(~) []` by default), `LastConfigure`, `LastRunStart`,
`CustomFcns`, `Conditions` (every `addCondition` so far) — the four things
[replayed](#what-a-restarted-worker-is-told) to a worker at its handshake — and `LiveSeq` /
`MetricSeq` (`-1`), the last sequence number a consumer took.

## Events

Each carries a [[mabr.compute.MessageEventData|mabr.compute.MessageEventData-Class-Reference]].

| Event | `Role` | `Data` | Fires when |
|---|---|---|---|
| `Finalized` | `'dsp'` | the worker's reply: `.runId`, `.result` (`Pipeline.finalize`'s struct), `.error` (`''` on success) | the DSP worker finished a `Finalize` |
| `WorkerError` | either | `.identifier`, `.message` | a worker reported an error (its `State` is set to `Error`) |
| `RosterChanged` | `'metrics'` | the new `Roster` | the metrics worker's condition roster changed |

## Methods

### Lifecycle

| Method | What it does |
|---|---|
| `ComputeEngine(cfg,progressFcn)` | Requires a pool of **at least two** workers (one is the acquisition worker's). Creates and zeroes the three buffer files so their sizes are right before any worker maps them, then launches the DSP worker. `progressFcn` receives `char` status messages |
| `waitUntilReady(timeout)` | Bounded wait for the DSP handshake (default 60 s). **Never throws** — returns `hasDSP()` |
| `hasDSP()` / `hasMetrics()` | Ready and not dead |
| `canHaveMetrics()` | A third pool slot exists and the role has not been written off |
| `ensureMetrics()` | Launch the metrics worker if it is not running. Lazy — a session that never opens an analysis window never pays for it — and returns at once; the handshake arrives as a message |
| `kill()` | Send `Kill` to both workers |
| `delete()` | `kill`, then wait up to 5 s for each future to finish so its pool slot is free, then delete listeners and cancel |

On each handshake the worker's process priority is set with
`mabr.acq.Engine.set_priority`: `'below normal'` for the DSP worker, `'idle'` for the
metrics worker, which runs user code. Both always sit below the acquisition worker — on a
real-time audio rig these are the processes that must lose when the CPU is short.

### Configuration and run state

| Method | What it does |
|---|---|
| `configure(dacSampleRate,window,filters,artifacts,gain)` | Broadcast `Cmd.Configure` to both workers: the rate, the window, both policies as their `toStruct` forms, and the gain (default `1`). Re-sent on every change so every process agrees about what a sweep is. **The rate is not optional** — a worker builds its `mabr.Config` from it and steps nothing before one arrives |
| `runStart(info)` | Broadcast `Cmd.RunStart` (the run info of `Pipeline.beginRun`, plus the bank's `Meta`). Restarts the watchdog clock |
| `runEnd(runId)` | Broadcast `Cmd.RunEnd` (default `CurrentRunId`) |
| `finalize(runId,seq)` | Ask the DSP worker to finalize; the reply arrives as `Finalized`. Returns `false` when there is no DSP worker to ask, and the caller finalizes itself |
| `addCondition(c)` | Send one finalized `ConditionStore` condition to the metrics worker, and keep it for replay |
| `clearConditions()` | Forget the session table, here and on the worker |
| `setPeriods(livePeriod,metricPeriod)` | Retune either cadence (empty = keep) and republish the request table |

### What consumers read

| Method | What it does |
|---|---|
| `live()` | `[stats,changed]` — the DSP worker's latest publish for the run in progress (the `Pipeline.step` struct plus `ReqSeq`), or `[]`; and whether anything new was read since the last call, so a tick with nothing new does nothing. A torn read, or a publish for another run, returns `[]` |
| `values(slot)` | The metrics worker's latest values for one slot, or `[]` (no worker, nothing published, or a publish whose roster has not arrived yet). Fields below |
| `reportStall(role,why)` | A consumer's own evidence a worker is wedged — the controller's finalization timeout — handled exactly as the watchdog's: one relaunch, then written off |
| `isStalled(slot)` | Is this slot flagged in `StalledSlots`? |

`values(slot)` returns:

| Field | Meaning |
|---|---|
| `Values` | `[1 × nConds]` this slot's metric per condition (NaN = nothing to report) |
| `Keys`, `Params` | The roster those columns are, from `Roster` |
| `NumSweeps`, `Live` | Per condition: clean sweeps behind it, and whether it is the run in progress |
| `RosterId` | Which roster |
| `Current` | Whether the values answer the request table **as it stands now**. A metric just changed is answered a cycle later, and the old metric's numbers must not be drawn under the new one's name |
| `Incomplete` | A time budget cut this slot short |
| `Age` | Seconds since the worker last published |

### Job slots

| Method | What it does |
|---|---|
| `acquireSlot()` | A free slot for one analysis window (and `ensureMetrics`), or `[]` when all are taken |
| `releaseSlot(slot)` | Free it and clear its job, custom function, stall flag and period |
| `setJob(slot,metricIdx,window)` | `metricIdx` indexes `mabr.metrics.online.catalog`, or is `RequestBuffer.Custom` after `setCustomMetric`; `window` is `[t0 t1]` ms (`[0 0]` = all). Clears the slot's stall flag |
| `setSlotPeriod(slot,period)` | The window's refresh interval; the worker cycles at the fastest held slot's |
| `setCustomMetric(slot,fcn)` | Push a user metric function over the queue — a function handle cannot live in a memory map |

## Private and static helpers

Private: `launch` (a fresh `DataQueue` and `afterEach`, then `parfeval` of
`mabr.compute.compute_loop(mabr.Config.root,queue,role)`), `onMessage` (the dispatcher for
`handshake` / `state` / `roster` / `finalized` / `error`), `replay`, `watchRelaunch`,
`watchSilence`, `stall`, `markDead`, `broadcast`, `sendTo` (silently skips a worker that is
not ready or is dead), `writeRequests`, `report`. Static private: `newWorker(role)`,
`field(role)`, `future_failed(w)`.

## Slots: one per analysis window

Each [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] takes a slot at `attach`,
up to `Config.MaxComputeJobs` (8). A window opened with none free evaluates in-process and
nothing else changes. Everything about a job except a custom function travels in the
[[mabr.compute.RequestBuffer|mabr.compute.RequestBuffer-Class-Reference]], whose `Seq`
doubles as the request revision; the worker echoes it back as `ReqSeq`, which is what
`values().Current` compares.

## What a restarted worker is told

A late-launched or relaunched worker missed things. At its handshake it is sent, in order:
the last `Configure`; for the metrics worker, every condition finalized so far and every
custom metric still held; and, if a run is in progress, its `RunStart`.

## Errors

| Identifier | Raised by |
|---|---|
| `mabr:compute:ComputeEngine:poolTooSmall` | The constructor, when there is no pool or it has fewer than two workers. Size it first with [[mabr.pool\|mabr.pool-Class-Reference]] |

## Usage

Normally `mabr.ui.AcqController` builds one when its fifth constructor argument asks for
the workers. By hand:

```matlab
cfg = mabr.Config;
mabr.pool(3);                                   % acquisition + DSP + metrics
ce  = mabr.compute.ComputeEngine(cfg, @(s) disp(s));
if ~ce.waitUntilReady(60)
    disp('No DSP worker; compute in-process.');
end

ce.configure(cfg.DACSampleRate, [0 0.01], mabr.FilterPolicy, mabr.ArtifactPolicy);
ce.runStart(struct('RunId',1,'StimIndex',seq,'Stimuli',unique(seq,'stable')));
[stats,changed] = ce.live();                    % poll from a timer
ce.runEnd(1);

slot = ce.acquireSlot();                        % one analysis window
ce.setJob(slot, 1, [1 8]);                      % catalog entry 1, 1-8 ms
V = ce.values(slot);
ce.releaseSlot(slot);

delete(ce);
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.compute_loop|mabr.compute.compute_loop-Class-Reference]] — what it launches
- [[mabr.compute.Cmd|mabr.compute.Cmd-Class-Reference]], [[mabr.compute.State|mabr.compute.State-Class-Reference]] — the protocol
- [[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] — the discipline behind all three buffers
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — its owner
- [[mabr.ui.MetricPlot|mabr.ui.MetricPlot-Class-Reference]] — the slot holders
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — the same shape, for the acquisition worker
- [[mabr.pool|mabr.pool-Class-Reference]] — sizes the pool before any of this
- [[Verification Suite]] — `verify_compute_worker`
