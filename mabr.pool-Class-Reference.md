# `mabr.pool` Function Reference

The parallel pool MABR's workers run on, made **at least** a given size before the first
worker launches: [+mabr/pool.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/pool.m).
A top-level package function, not a class.

Read [[Compute Workers]] and [[Acquisition Engine]] first for why there are one to three
workers; [[mabr.shutdownPool|mabr.shutdownPool-Class-Reference]] is its counterpart.

## Table of contents

- [Signature](#signature)
- [Flow](#flow)
- [Why the size has to be right before the first worker](#why-the-size-has-to-be-right-before-the-first-worker)
- [Behaviour](#behaviour)
- [Callers](#callers)
- [Usage](#usage)
- [See also](#see-also)

## Signature

```matlab
[pool, ok] = mabr.pool(minWorkers, progressFcn)
```

| Argument | Default | Meaning |
|---|---|---|
| `minWorkers` | `1` | The fewest workers the pool must have. Rounded, and at least 1 |
| `progressFcn` | `@(~) []` | Called with a one-line status string at each step — `mabr.ui.App` points it at its status line, since a first launch takes 30–60 s |

| Output | Meaning |
|---|---|
| `pool` | The pool now current — reused, recreated, or the single-worker fallback |
| `ok` | `true` when `pool` has at least `minWorkers` workers. A report, not a promise: `false` means the caller must decide what to do without the workers it asked for |

## Flow

```mermaid
flowchart TB
    A["gcp('nocreate')"] --> B{pool open?}
    B -- no --> M["parpool('Processes', minWorkers)<br/>(falls back to 'local')"]
    B -- yes --> C{"NumWorkers ≥ minWorkers?"}
    C -- yes --> R1["reuse it<br/>ok = true"]
    C -- no --> D{"busy?<br/>FevalQueue has running<br/>or queued futures"}
    D -- yes --> R2["keep it as it is<br/>ok = false, logged"]
    D -- no --> X["delete(pool)"] --> M
    M -- succeeds --> R3["ok = true"]
    M -- throws --> F["log the error<br/>parpool with 1 worker"] --> R4["ok = (minWorkers ≤ 1)"]
```

## Why the size has to be right before the first worker

A pool **cannot be resized** once it exists, and MABR's workers **never return** — the
acquisition loop and the compute loops run for the whole session. A `parfeval` onto a pool
with no free worker would sit queued forever. So the size has to be settled *before* the
first worker launches, which is why:

- `mabr.ui.App.ensureController` calls `mabr.pool(1 + 2*useCompute, …)` — one worker for
  acquisition, two more for the DSP and metrics compute workers when the **Background
  compute workers** preference is on — *before* it builds a controller;
- `mabr.acq.Engine` does **not** size a pool. Its `ensure_pool` (from which this function
  was lifted) still reuses whatever pool exists and creates a one-worker pool only when
  there is none, so when `mabr.pool` has run first the engine just takes that pool.

## Behaviour

- **Never shrinks.** A pool with more workers than asked for is reused as it is — a bigger
  pool than needed costs nothing here.
- **A busy pool is never deleted.** "Busy" means anything running or queued on the pool's
  `FevalQueue`. A too-small busy pool is returned unchanged with `ok = false` and a
  level-1 log message. On a release without the `FevalQueue` properties the pool is
  treated as busy — the safe answer.
- **Acquisition never depends on the optional workers.** If the cluster profile cannot
  supply `minWorkers` (a two-core machine defaults to two), the error is logged and a
  single-worker pool is made instead, with `ok = false`. The App then reports it and runs
  without compute workers for the session.
- **`'Processes'` first, `'local'` as the fallback** profile name, for older releases.

`mabr.shutdownPool` applies the same busy test before deleting a pool, for the same reason:
anything still on it belongs to somebody else.

## Callers

| Caller | Asks for | On `ok = false` |
|---|---|---|
| `mabr.ui.App.ensureController` | `1 + 2*useCompute` | Status line says the pool could not be sized, and the controller is built without compute workers |
| `tests/verify_compute_worker.m`, `tests/verify_stimulus_alignment.m` | `3` | The worker parts **skip and pass** — see [[Verification Suite]] |

## Usage

```matlab
% Room for acquisition plus both compute workers
[p, ok] = mabr.pool(3, @(msg) disp(msg));
if ~ok
    warning('Pool has %d worker(s); running without compute workers.', p.NumWorkers);
end
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.shutdownPool|mabr.shutdownPool-Class-Reference]] — takes the pool away again when MABR closes
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — `ensure_pool`, which reuses what this made
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — launches the two workers the extra slots are for
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — `ensureController`, and the **Background compute workers** preference
- [[Compute Workers]], [[Acquisition Engine]]
