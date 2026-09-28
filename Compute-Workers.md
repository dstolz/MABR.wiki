# 🧮 Compute Workers

> **Track:** 🛠️ Developer · `+mabr/+compute/` — the signal processing between the ring buffer and everything that looks at it, and the two optional worker processes that run it so the GUI process does not have to. Users need only one setting: **Settings ▸ Background compute workers**, on by default.

## Why

Every number MABR shows while a schedule runs is computed from recorded samples: sweeps are extracted from the ring buffer, filtered, judged for artifact, correlated, and averaged per condition twenty times a second, and every open [[analysis window|Online Analysis]] re-evaluates its metric over every condition on its own clock. Done in the GUI process, all of that competes with drawing on one thread — with a progress window and an analysis window open the live trace had fallen from ~13 Hz to ~1 Hz — and at the end of every run the same process resampled and filtered the whole block before the next one could start.

The workers move all of it out. The GUI process **polls and draws**; the arithmetic runs elsewhere, and the processes agree because they run the **same code**.

## Processes and channels

```mermaid
flowchart LR
    subgraph GUI["GUI process"]
        CE["mabr.compute.ComputeEngine<br/>send · afterEach · watchdog"]
        CTRL["AcqController<br/>(+ its own Pipeline, the fallback)"]
        MP["MetricPlot windows<br/>(one slot each)"]
    end
    subgraph DSPW["DSP worker (below normal)"]
        DL["compute_loop('dsp')<br/>Pipeline every 50 ms"]
    end
    subgraph METW["metrics worker (idle, lazy)"]
        ML["compute_loop('metrics')<br/>Pipeline + ConditionStore + evaluateJobs, every 1 s"]
    end
    RING["ring_signal.dat / ring_timing.dat<br/>(written by the acquisition worker)"]
    LIVE["compute_live.dat<br/>LiveBuffer"]
    METF["compute_metrics.dat<br/>MetricBuffer"]
    REQ["compute_requests.dat<br/>RequestBuffer"]

    CE -->|"Cmd over PollableDataQueue"| DL
    CE -->|"Cmd over PollableDataQueue"| ML
    DL -->|"state / error / finalized"| CE
    ML -->|"state / error / roster"| CE
    RING -.->|read-only| DL
    RING -.->|read-only| ML
    RING -.->|read-only| CTRL
    DL -.->|writes| LIVE
    ML -.->|writes| METF
    CE -.->|writes| REQ
    REQ -.->|read| DL
    REQ -.->|read| ML
    LIVE -.->|"polled by the LiveTimer"| CTRL
    METF -.->|polled| MP
    CTRL --- CE
    MP --- CE
```

Each worker is one `parfeval` on the same parallel pool as the acquisition worker, running `mabr.compute.compute_loop(root, queue, role)` — one function, the `Engine.Role` idiom. The protocol is the acquisition engine's: a handshake that hands back a `PollableDataQueue` for commands, state and error reports on a `DataQueue`, and bulk data through memory-mapped files beside the ring files in `.runtime_data/`. **Neither worker talks to the other.** Both read the ring buffer and the request file; both are configured by the same `Configure`, so what they extract and how they judge it agree by construction.

| Role | Priority | Cadence | Does |
| --- | --- | --- | --- |
| **`dsp`** | `below normal` | `LivePeriod` 50 ms, while a run is in progress | Steps its `Pipeline` over the ring, publishes the run's statistics to `LiveBuffer`; on `Finalize`, performs the finalization DSP and replies with a `'finalized'` message carrying plain `parts` |
| **`metrics`** | `idle` | `MetricPeriod` 1 s, between runs too | Steps its *own* `Pipeline` (the online metrics need the sweep matrix, which the live surface deliberately does not carry), keeps the session's condition table, evaluates each window's metric, publishes to `MetricBuffer`. **The process user-supplied metric functions run in** |

The acquisition worker runs `high priority` above both: this is a real-time audio rig, and these are the processes that must lose when the CPU is short. `mabr.acq.Engine.set_priority` applies all three through .NET.

## The pipeline

[[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] is the one implementation of everything computed from samples while a schedule runs — lifted out of `AcqController`'s live tick and `finalize_run` so that one object can be stepped by a worker or, with no worker, by the controller itself:

```matlab
p = mabr.compute.Pipeline(cfg);
p.configure(window,filters,artifacts,gain);   % designs the chain at the ADC rate
p.beginRun(runInfo);                          % what the onsets belong to
stats = p.step(ringBuffer);                   % one cycle: [] until a sweep is complete
S     = p.sweeps();                           % the filtered sweeps behind it
F     = p.finalize(ringBuffer,seq);           % the DSP half of finalizing a run
p.endRun();
```

- **`step` returns sufficient statistics, never sweeps** — the latest sweep, `Corr`, the counts, and per condition the mean, SD and counts. Every band the live view draws is a function of `(mean, SD, n)` (`mabr.metrics.band_from_stats`, term for term the same arithmetic as `error_band`), so that is all a view needs, and it is small enough to publish twenty times a second (~60 KB at sixteen conditions and a 20 ms window). `sweeps()` is there for the consumers that need the matrix.
- **Incremental and exact.** `extract_sweeps` caches the raw windowed sweeps in its cursor; `Pipeline` keeps a parallel *filtered* cache and passes only newly windowed sweeps through `filtfilt`. That is bit-identical to filtering the whole matrix every time — `FilterPolicy.apply` is column-wise and both artifact criteria judge a sweep on its own samples — and turns a cycle's cost from *all sweeps so far* into *sweeps since the last cycle*. A `configure` that changes the chain or the window throws the cache away; one that changes only the artifact policy re-judges it without refiltering.
- **Baseline and response are filtered together** (`filterRows`), as one contiguous `[pre post]` segment per sweep, which doubles the length available to `filtfilt` and keeps the edge transient in the baseline rather than on the first milliseconds of the response.
- **Converter units in, electrode volts out.** Every signal sample read from the ring is divided by `Gain` (`mabr.AudioSettings.AmplifierGain`) before anything else; the timing channel is never scaled.
- **`finalize`** reads the whole block, recovers the onsets, `resample`s to the ADC rate, splits by stimulus (compacting an intermixed run's sweep windows), filters, and judges — returning plain `parts` (raw and filtered decimated traces, onsets, flags). The controller's `assemble_blocks` turns them into `Recording`s and `Block`s, adopting each filtered trace through `Recording.withProcessed`, so no consumer of a `Block` filters it again.
- **Preview, not verdict.** The artifact flags `step` reports are a preview; the authoritative call is made at finalization on the decimated whole-trace-filtered `Recording`, under the same policy and the same `detect_artifacts`.

Three callers, one object: the DSP worker, the metrics worker, and the controller when no worker is available. A controller built without workers — which is what every verification script builds — is the in-process path *by construction*. `Pipeline.StepCount` is the detector: a controller served by the DSP worker never steps its own.

## Lifecycle

```matlab
[pool,ok] = mabr.pool(3);                           % BEFORE any worker launches
ce = mabr.compute.ComputeEngine(cfg,progressFcn);   % maps the buffers, launches the DSP worker
ce.waitUntilReady();                                % bounded; never throws
ce.configure(fs,window,filters,artifacts,gain);     % broadcast; re-sent on every policy change
ce.runStart(info);                                  % RunId, StimIndex, Stimuli, Labels, Meta
[stats,changed] = ce.live();                        % the LiveTimer's poll
ce.runEnd(id);
ce.finalize(id,seq);                                % reply arrives as the Finalized event
slot = ce.acquireSlot(); ce.setJob(slot,metricIdx,window); V = ce.values(slot);
```

[[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] is the client facade for both roles, shaped like `mabr.acq.Engine`. The DSP worker launches with it; the metrics worker launches **lazily** (`ensureMetrics`), when the first analysis window takes a slot, so a session that never opens one never pays for it. Whatever a late-launched or relaunched worker missed is **replayed at its handshake**: the last `Configure`, the run in progress, the custom metrics, and (metrics) every condition finalized so far.

`mabr.ui.AcqController` owns the engine — its fifth constructor argument asks for it — and is the only thing that sends it run state; `set.Filters`/`set.Artifacts`/`set.Window`/`set.AmplifierGain` call `configure_pipeline`, which reconfigures its own pipeline and broadcasts `Configure`. `mabr.ui.MetricPlot` takes a slot in `attach` and pushes its metric, window and refresh interval with every setting change.

| Event | Payload |
| --- | --- |
| `Finalized` | `MessageEventData.Data` = the reply: `runId`, `result` (the `parts`), `error` |
| `WorkerError` | a worker reported an error |
| `RosterChanged` | the metrics worker's condition roster changed |

## Commands and messages

[[mabr.compute.Cmd|mabr.compute.Cmd-Class-Reference]] — client to worker, one set for both roles; each ignores what it does not handle:

| Command | Payload | Handled by |
| --- | --- | --- |
| `Configure` | `DACSampleRate`, `Window`, `Filters`, `Artifacts` (the policies' `toStruct` forms), `AmplifierGain` | both |
| `RunStart` | `RunId`, `StimIndex`, `Stimuli`, `Labels`, `Meta` | both |
| `RunEnd` | `RunId` | both |
| `Finalize` | `RunId`, `StimIndex` | dsp |
| `AddCondition` / `ClearConditions` | a `ConditionStore` condition | metrics |
| `SetCustomMetric` | `Slot`, the function handle | metrics |
| `Kill` | — | both |

**The sample rate is not optional.** A compute worker needs it for the decimation stride and the filter design, so it builds `mabr.Config(fs)` from `Configure` and steps nothing before one arrives. Function handles travel over the queue because they cannot live in a memory map; everything else about a job rides in the request buffer.

Worker to client: `handshake` (`cmdQueue`, `pid`, `role`), `state` ([[mabr.compute.State|mabr.compute.State-Class-Reference]]: `Idle`, `Ready`, `Working`, `Finalizing`, `Error`), `error`, `roster` (metrics: which condition each published column refers to), `finalized` (dsp).

## The publish buffers

[[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]] holds the discipline once; three subclasses supply the layouts:

| Buffer | File | Writer → reader | Carries |
| --- | --- | --- | --- |
| [[LiveBuffer\|mabr.compute.LiveBuffer-Class-Reference]] | `compute_live.dat` (~17 MB) | DSP worker → GUI | `Pipeline.step`'s struct — `read()` returns exactly it, which is what lets the live tick be the same code either way |
| [[MetricBuffer\|mabr.compute.MetricBuffer-Class-Reference]] | `compute_metrics.dat` (~30 KB) | metrics worker → GUI | one value per job per condition, plus clean counts and a live flag |
| [[RequestBuffer\|mabr.compute.RequestBuffer-Class-Reference]] | `compute_requests.dat` | GUI → both | the two cadences and the per-slot job table (`Active MetricIdx WinLo WinHi`; `MetricIdx = -1` is a custom function sent over the queue) |

```mermaid
sequenceDiagram
    participant W as writer
    participant F as memory-mapped file
    participant R as reader
    W->>F: fill the IDLE half
    W->>F: flip Half to name it
    W->>F: bump Seq
    R->>F: read Seq
    R->>F: read the half Half names (lazy row slices)
    R->>F: read Seq again
    Note over R: Seq moved → payload may be torn,<br/>keep the previous one and retry next poll
```

Every payload field exists in **two halves**, encoded in the field's shape — a per-half `[m x n]` is stored `[2m x n]`, a per-half column `[m x 2]` — never a third dimension. The `Seq` re-check is the **correctness** guarantee; the halves are the **fast path**, so a read succeeds first time in steady state. Readers slice rows (`memmapfile` subscripting is lazy) and never read the file.

A worker publishes on **every** cycle of a run, sweeps or none (`Pipeline.emptyStats` is the heartbeat), so a `Seq` that has not moved for far longer than the cadence is the one thing a wedged worker and a live one do not share.

Sizes come from `mabr.Config`: `MaxComputeSamples` (2048 — a sweep's baseline plus response, ~85 ms at 12 kHz), `MaxComputeConditions` (256), `MaxComputeJobs` (8 analysis windows). A window or a run over them is **refused** with an error, never truncated.

## The metrics worker's table

[[mabr.compute.ConditionStore|mabr.compute.ConditionStore-Class-Reference]] is the per-condition sweep table the online analysis is computed over — a plain struct array (a value, so a copy can travel to a worker), built by the same static functions in the window and the worker. Two rules are load-bearing: `merge` **accumulates** (a repeat or make-up run adds its sweeps to the condition rather than replacing it), and `conditions` lets a **live** condition override the finalized one of the same stimulus. `mabr.compute.evaluateJobs` is the evaluation loop — one number per job per condition, through `mabr.metrics.online.context` — with an optional time `budget` so a slow-but-finite metric over eighty conditions publishes the ones it finished rather than holding the pass. A metric that throws costs its own point, not the pass.

## Degradation, per role

**`hasDSP()`** and **`hasMetrics()`** say whether each worker is up, and every consumer checks before it asks. Absent means never launched, not yet handshaken, or declared dead — **never merely slow**. A consumer that finds no new publish keeps its last values with a note; only a worker that is gone sends the work back in-process. Computing in-process the moment a worker is slow would reproduce the overload the workers exist to remove, at exactly the moment the machine is struggling.

| DSP worker | metrics worker | What happens |
| --- | --- | --- |
| up | up | Live view from published statistics; analysis windows read their slots. No DSP in the GUI process |
| up | absent | Live view as above; analysis windows evaluate in-process (there is no sweep matrix in the foreground, so only finalized conditions are plotted) |
| absent | — | The controller steps its own pipeline; everything is as it was before the workers existed |

A DSP worker that dies mid-run is covered on the next tick: the controller's own pipeline has been following the run too, and re-extracts from the ring, which still holds it.

**The watchdog** rides the consumers' own polls; there is no timer. Silence is judged only *after* reading the sequence word — a run's preparation can take seconds between `runStart` and the first tick while the worker heartbeats throughout. A worker silent for far longer than its cadence is `cancel`-ed and relaunched **once**; `cancel` interrupts MATLAB code, but a hang inside a builtin or MEX may not answer it, so if the fresh handshake never arrives the role is written off for the session and the status line says so. **The pool is never deleted or recreated mid-acquisition** — that would kill the acquisition worker.

**Finalization** is asynchronous with a DSP worker: `on_block_completed` sends `Finalize` and returns with `ProgState` in `BlockComplete`; the reply, or a single-shot timeout (`AcqController.FinalizeTimeout` = 30 s plus a per-sample allowance), runs the schedule-advance tail. On timeout the run is finalized in the GUI process from the ring buffer — nothing overwrites it until the next `Run` — and the worker is reported as stalled.

## The metrics worker and untrusted code

The metrics worker is a *separate* process for one reason: user-supplied metric functions are the only untrusted code in the system, and a MATLAB worker is single-threaded, so a hung one cannot be interleaved around. In its own process a hang costs the analysis windows and nothing else — the live trace, the advance criterion and finalization are unreachable from it.

When the metrics worker stalls, every custom metric is suspect (there is no telling which one hung): all are dropped from the relaunched worker, their slots are flagged (`StalledSlots`), and a window whose slot is flagged shows a note and evaluates **nothing** in-process — a hang in the GUI is the outcome the third worker exists to prevent. Picking another metric clears the flag. `mabr.metrics.online.validate` still runs at selection time, so a metric that throws or returns the wrong shape never reaches the worker; only a genuine hang does.

## The preference and the pool

The workers need a pool of three, and a pool cannot be resized once the acquisition worker is on it (the acquisition loop never returns). So the setting is a **preference** (`MABR`/`ComputeWorker`, default on; **Settings ▸ Background compute workers**) that `App.ensureController` reads before building a controller, sizing the pool with `mabr.pool(3 or 1)`. It is a `configControls` entry — locked while a schedule runs — and takes effect at the next Start; `ensureController`'s reuse test includes `UsingCompute` beside Test Mode and the sample rate. A pool that cannot be sized (busy, or the cluster profile too small) costs the workers for the session and **never the acquisition**.

Killing a worker frees its *slot*, not the pool: deleting an `Engine`/`ComputeEngine` sends `Kill`, waits for the future, and leaves up to three idle worker processes resident. **Settings ▸ Shut down parallel pool on exit** (`MABR`/`ShutdownPool`, default on) runs `mabr.shutdownPool` last in `App.delete`, after every worker has been killed and waited for; it leaves a busy pool alone, since whatever is still on it is not MABR's.

## Testing

`verify_compute_worker` covers, with no hardware: the publish buffers (round-trip, the other half winning, the heartbeat, no torn reads under rapid publishing); a controller served by the DSP worker whose own pipeline is never stepped; the worker's statistics and finalization **bit-identical** to the in-process pipeline over the same ring bytes; priorities read back as set; the metrics worker matching the same window's in-process values, slots running out gracefully, and a hung custom metric contained and the worker relaunched without it; the advance criterion firing through the worker; and a DSP worker killed mid-run, with the run finalized anyway and the schedule completing. The worker parts **skip and pass** where the machine's cluster profile cannot provide three workers. `verify_stimulus_alignment` repeats its attribution checks through the workers, and `verify_live_refresh` guards the two-timer split that keeps the live trace at its frame rate with the progress and analysis windows open. Every other script builds its controller without workers and so exercises the in-process path. See [[Verification Suite]].

---

⬅️ [[Acquisition Engine]] · ➡️ Next: [[Stimulus Pipeline]]
