# `mabr.shutdownPool` Function Reference

Delete the parallel pool MABR's workers ran on — unless something else is still using it:
[+mabr/shutdownPool.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/shutdownPool.m).
A top-level package function, not a class, and the counterpart of
[[mabr.pool|mabr.pool-Class-Reference]]: that makes the pool the workers need, this takes
it away again once nothing needs it.

Read [[Compute Workers]] first for what runs on the pool.

## Table of contents

- [Signature](#signature)
- [Flow](#flow)
- [Why it exists](#why-it-exists)
- [A busy pool is never deleted](#a-busy-pool-is-never-deleted)
- [The preference and the call site](#the-preference-and-the-call-site)
- [Usage](#usage)
- [See also](#see-also)

## Signature

```matlab
[ok, why] = mabr.shutdownPool()
```

No arguments.

| Output | Meaning |
|---|---|
| `ok` | `true` only when a pool was open **and** was deleted. A report, not a promise |
| `why` | One line saying what happened, whichever way it went |

The possible outcomes:

| `ok` | `why` | Logged |
|---|---|---|
| `false` | `'No parallel pool was open.'` | no |
| `false` | `'The parallel pool is still busy, so it was left running (something other than MABR is using it).'` | level 1 |
| `true` | `'Parallel pool shut down (N worker(s) released).'` | level 1 |
| `false` | `'Could not shut down the parallel pool: …'` — `delete` threw | level 0, red |

It never throws, and is safe to call with no pool open or twice in a row — the second call
is simply the first row.

## Flow

```mermaid
flowchart TB
    A["gcp('nocreate')"] --> B{pool open?}
    B -- no --> R1["ok = false<br/>'No parallel pool was open.'"]
    B -- yes --> C{"busy?<br/>FevalQueue has running<br/>or queued futures"}
    C -- yes --> R2["ok = false<br/>left running, logged"]
    C -- no --> D["delete(pool)"]
    D -- succeeds --> R3["ok = true<br/>N worker(s) released"]
    D -- throws --> R4["ok = false<br/>error logged"]
```

## Why it exists

MABR's workers never return on their own — the acquisition loop runs for the whole
session. Deleting an `mabr.acq.Engine` or `mabr.compute.ComputeEngine` sends `Kill` and
waits for the future to finish, which frees the worker's *slot*, but leaves the **pool**
itself: one to three idle worker processes, each holding a MATLAB's worth of memory, for as
long as the MATLAB session lasts. Closing the GUI is the moment that stops being wanted.

## A busy pool is never deleted

"Busy" is the same test `mabr.pool` applies before resizing: anything running or queued on
the pool's `FevalQueue`. On a release without those properties the pool is treated as busy
— the safe answer, which keeps it.

The test only means something because of *when* it runs. By the time `mabr.ui.App.delete`
calls this, MABR's own workers have been killed **and waited for**, so anything still on
the pool belongs to somebody else — a `parfor` of the user's own in the same MATLAB session
— and cancelling that would cost work MABR knows nothing about. Closing MABR never cancels
it.

## The preference and the call site

| | |
|---|---|
| Called from | `mabr.ui.App.delete`, **last** — after every viewer window is gone and every worker above it has been killed and waited for |
| Gated on | `App.poolShutdownEnabled()`, the pref `MABR`/`ShutdownPool`, **default on** |
| Menu | **Settings ▸ Shut down parallel pool on exit** (`App.onPoolShutdown` toggles and saves it) |
| Control lists | Neither — it decides nothing until the window closes, so it is safe to click mid-schedule |

`poolShutdownEnabled` coerces what it reads back rather than trusting it: anything but a
nonzero logical or numeric scalar reads as **off**, so a hand-edited pref cannot throw on
the way out of the app, where there is nothing left to report it to.

Switch it off on a rig that keeps a pool warm for other work, or to skip the 30–60 s pool
relaunch across MABR restarts.

## Usage

```matlab
[ok, why] = mabr.shutdownPool();
fprintf('%s\n', why);

% The preference behind the menu item
setpref('MABR', 'ShutdownPool', false);   % leave the pool running on exit
```

`tests/verify_shutdown_pool.m` covers no pool, a busy pool, an idle pool, and the preference, and runs
**last** in `run_all_verifications` because it ends with no pool open — see
[[Verification Suite]].

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.pool|mabr.pool-Class-Reference]] — sizes the pool this deletes, with the same busy test
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — `delete`, `poolShutdownEnabled`, and the Settings menu
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]], [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the workers whose deletion leaves the pool behind
- [[Compute Workers]], [[Verification Suite]]
