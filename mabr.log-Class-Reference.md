# `mabr.log` Package Reference

Function-by-function reference for MABR's logging seam — `vprintf`, `configure`,
`logFile`, and `granaryAvailable`:
[+mabr/+log/](https://github.com/dstolz/MABR/tree/master/%2Bmabr/%2Blog).

The logger itself is [granary](https://github.com/dstolz/granary), a git submodule at
`external/granary`; this package is the **facade** that keeps MABR's own spelling and wires
granary to this installation. For where the log file is when something goes wrong, read
[[Troubleshooting]]; for the submodule, [[Installation]].

## Table of contents

- [Package diagram](#package-diagram)
- [One front door, and granary behind it](#one-front-door-and-granary-behind-it)
- [Functions](#functions)
- [`vprintf`](#vprintf)
- [`configure`](#configure)
- [`logFile`](#logfile)
- [`granaryAvailable`](#granaryavailable)
- [Without granary](#without-granary)
- [Usage](#usage)
- [See also](#see-also)

## Package diagram

A package of functions plus one class, drawn as a `classDiagram`: `<<function>>` marks a
package function, `$` its callable form, `#` a local (file-private) function. Return values
are in the [Functions](#functions) table.

```mermaid
classDiagram
    class vprintf {
        <<function>>
        +vprintf(verbose_level, [red], msg, [values...])$
        +vprintf(verbose_level, [red], exception)$
        #fallback(verbose_level, ...)
        #exceptionText(me)
        #hasField(x, name)
        #notifyOnce()
    }
    class configure {
        <<function>>
        +configure()$
        +configure('-reset')$
    }
    class logFile {
        <<function>>
        +logFile()$
    }
    class granaryAvailable {
        <<function>>
        +granaryAvailable()$
    }
    class StimgenLogSink {
        +emit(level, red, msg, args)
    }

    vprintf ..> configure : every call (cached)
    vprintf ..> granary_printf : when available
    configure ..> granaryAvailable
    configure ..> granary_config : LogRoot, LogDirName, PrefGroup, FacadeFiles
    logFile ..> configure
    logFile ..> granary_Logger : flush, LogFile
    StimgenLogSink ..> vprintf : forwards stimgen
    MABR_m ..> configure : at startup
```

How a message travels:

```mermaid
flowchart LR
    C["~130 call sites<br/>mabr.log.vprintf(...)"] --> V[vprintf]
    SG["stimgen.util.vprintf"] --> SK[StimgenLogSink] --> V
    V --> Q{"configure()<br/>granary present?"}
    Q -->|yes| G["granary.printf"]
    G -->|"level ≤ GVerbosity"| CW[command window]
    G -->|"level ≤ GLogVerbosity"| F["repo/.error_logs/<br/>error_log_ddmmmyyyy.txt"]
    Q -->|no| FB["fallback: command window only<br/>+ one red notice"]
```

## One front door, and granary behind it

Every message MABR prints to the command window and every line in `.error_logs/` goes
through `mabr.log.vprintf`. It used to *be* the logger; it is now a facade that hands the
call straight to `granary.printf`, whose calling convention is identical — so none of the
call sites changed.

Three behaviours did change, and all three are granary's:

| | Before | Now |
|---|---|---|
| **Gates** | One, `GVerbosity`, deciding console *and* file | Two: `GVerbosity` (default `1`) for the command window, **`GLogVerbosity` (default `Inf`)** for the file. Quieting the console no longer throws away the record that explains a failure |
| **Messages with no values** | Read as a printf format — a runtime-built string (`me.message`, a Windows path) was mangled by its own `\` and `%` | **Literal text.** With values it is a format string, exactly as documented |
| **Exceptions** | One timestamped line per stack frame, each attributed to the logger | **One record** — identifier, message, stack, nested causes — attributed to the catch site |

The cost of the second gate is that a level-3 or level-4 message now pays for formatting
and a file write even when the console is quiet. MABR has one level-3 call site and none in
a per-frame loop, so the default is left as granary ships it; lower `GLogVerbosity` on a
rig where it matters.

> 🔑 **Nothing in this package throws.** Logging runs inside `catch` blocks, and a logger
> that raised while reporting a failure would replace the failure the operator needed to
> see.

## Functions

| Function | Returns | What it does |
|---|---|---|
| `vprintf(verbose_level,[red],msg,[values...])` | — | Log one message: to granary when present, to the command window otherwise |
| `vprintf(verbose_level,[red],exception)` | — | Log an `MException` (or any struct carrying `.message`) as one record |
| `configure()` | `[ok,why]` | Wire granary to this installation. Idempotent, cached per MATLAB process |
| `configure('-reset')` | `[ok,why]` | Forget the cached answer, wire granary again, rebuild the logger |
| `logFile()` | `[p,dir]` | Path of today's log file (flushed first) and its folder; `''` without granary |
| `granaryAvailable()` | `[tf,msg]` | Is granary on the path? With an actionable message when it is not |

The fifth member of the package is the class
[[mabr.log.StimgenLogSink|mabr.log.StimgenLogSink-Class-Reference]], which routes stimgen's
messages in through `vprintf`.

## `vprintf`

```matlab
mabr.log.vprintf(verbose_level, msg)
mabr.log.vprintf(verbose_level, red, msg, value1, value2, ...)
mabr.log.vprintf(verbose_level, red, exception)
```

| Level | Meaning |
|---|---|
| `-1` | Log the message, do not print it to the command window |
| `0` | Critical |
| `1` | Low — generally useful information (the `GVerbosity` default) |
| `2` | Medium — helpful for debugging |
| `3` | High — lots of detail; may perturb critical timing |
| `4` | Trace — per-iteration detail |

`granary.Level` gives the levels names (`LogOnly`, `Critical`, `Info`, `Debug`, `Verbose`,
`Trace`) and may be passed in place of the number.

| Argument | Rule |
|---|---|
| `red` | Optional. It is a flag only when it is a numeric or logical **scalar with something after it**; true prints in red |
| `msg` with values | A printf format string |
| `msg` with no values | **Literal text** — nothing is interpreted |
| `msg` as `MException` or struct with `.message` | One record: identifier, message, stack, causes (a timer `ErrorFcn` event qualifies) |
| trailing newline | Never needed; stripped if present |

| Global | Default | Gates |
|---|---|---|
| `GVerbosity` | `1` | The command window |
| `GLogVerbosity` | `Inf` | The log file — every message, however quiet the console |

`vprintf` calls `configure()` on **every** message rather than caching the answer itself.
The answer *is* cached, one level down, so this costs a function call reading a persistent
flag — and keeping the decision in one place is what lets `configure('-reset')` re-make it
(to pick up a submodule fetched mid-session, or to exercise the fallback) without
`clear functions`. It is also why a **parallel worker** is wired correctly: the acquisition
and compute workers are separate MATLAB processes with their own copy of granary's settings,
and their first message configures them.

`vprintf` is registered with granary as a facade (see [`configure`](#configure)), so the
caller column of the log names the code that logged rather than `vprintf.m`.

## `configure`

`ok = mabr.log.configure()` tells granary the four things a library cannot discover about
its host, and returns `true` when granary is present and configured. `[ok,why]` also
returns the reason for a false `ok` — `granaryAvailable`'s message, or
`granary could not be configured: …`.

| granary setting | Value | Why |
|---|---|---|
| `LogRoot` | `mabr.Config.root` | granary's default is `tempdir`. MABR has always kept its daily log with the toolbox, and the offline half of a bug report goes looking for it there |
| `LogDirName` | `'.error_logs'` | With `LogRoot`, reproduces `<repo>/.error_logs/error_log_<ddmmmyyyy>.txt` exactly — the change of logger moved nobody's logs. `mabr.Config.errorLogDir` names the same folder |
| `PrefGroup` | `'MABR'` | An operator's `granary.setLogDir` override then sits with every other MABR preference, rather than in a group named after a dependency |
| `FacadeFiles` | `{'vprintf.m','StimgenLogSink.m'}` | **The one that bites.** granary credits each line to the frame that raised it, skipping its own package and any front door the host names. Unnamed, MABR's two front doors would appear as the origin of every message they carry, at one fixed line |

`'vprintf.m'` is matched **by filename**, so it also covers stimgen's own front door
(`+stimgen/+util/vprintf.m`) and attribution passes through to the stimgen code that
logged — which is the point of the sink.

After `granary.config(...)` it calls `granary.Logger.instance('-reset')`: a sink resolves
its directory when it is constructed, so a logger built by an earlier `granary.printf` —
before MABR configured anything — would otherwise stay pointed at `tempdir`.

**Who calls it.** `MABR.m`, right after setting the path and before anything logs, so the
first message of the session lands in `.error_logs/` — and so a missing submodule is
reported (as a `MABR:granaryMissing` warning) at the one moment the user is looking at the
command window. Then lazily from `vprintf`, in every process that logs.

**When to reset.** `configure('-reset')` forgets the cached answer. Restarting MABR is the
ordinary route, but two cases need it mid-session: the submodule fetched and added to the
path, and anything that has reset granary's own settings out from under MABR — notably
granary's smoke test (`external/granary/tests`, which `MABR.m`'s `genpath` puts on the
path), which ends with `granary.config('-reset')` and leaves the session logging to
`<tempdir>` with the caller column unattributed. The cached answer is deliberately not
re-verified per message: `configure` is called on every one, suppressed messages included,
and granary's whole gate costs less than the check would.

## `logFile`

`p = mabr.log.logFile()` returns the full path of the daily log the **next** message will
land in — `<logdir>/error_log_<ddmmmyyyy>.txt` — which is what "open the current log"
means: today's file, whether or not anything has been written to it yet.

| Output | Value |
|---|---|
| `p` | The file, or `''` when granary is not on the path (nothing is being written) |
| `dir` | The folder holding it — `<repo>/.error_logs` by default, or wherever `granary.setLogDir` moved it |

The file is **flushed before the path is returned**, so a caller about to read it — a bug
report, a diagnostic checking the log is live — sees the tail rather than whatever had
reached disk before the last buffered write. Never throws.

## `granaryAvailable`

`[tf,msg] = mabr.log.granaryAvailable()` returns `true` when granary has been initialized
and is visible to MATLAB; `msg` is an actionable message for the false case, suitable for a
status line, a warning, or a tooltip:

> The granary logging package is not on the MATLAB path. It ships as a git submodule: run
> "git submodule update --init" in the MABR folder, then restart MABR. Until then MABR
> prints to the command window but writes no log file.

It tests for the **class** `granary.Logger` rather than the `granary.printf` function, so a
stale MABR-shaped shadow of the name on someone's path cannot read as the package being
present. `exist(...,'class')` does not reliably see a classdef living in an `@Logger`
folder inside a package — which is how granary ships it — so the check falls back to
`meta.class.fromName('granary.Logger')`.

It is the same idiom as `mabr.stim.stimgenAvailable`, with the opposite verdict about
necessity — see below.

## Without granary

Unlike stimgen, granary is **not optional**: it is the toolbox's only logger, and a clone
missing it loses the daily `.error_logs/` file that explains a failure after the fact.
It is deliberately **not fatal** either — a logger that threw would take down the app at
startup and make the error about the missing logger itself unloggable.

So without the submodule, `vprintf` falls back to printing on the command window:

- **Once per process**, in red: `MABR: ` followed by `granaryAvailable`'s message.
- The same calling convention and format policy as granary — literal text with no values,
  a red flag only when followed by a message, one record per exception (identifier,
  message, and `name (line n)` per frame) — so a message reads the same whether or not the
  submodule was fetched.
- Gated on `GVerbosity` alone (reset to `1` if unset or invalid). A malformed level is
  treated as critical rather than silently dropped; a negative level prints nothing, since
  log-only has no log to go to.
- Timestamped `HH:MM:SS.sss`, red messages to `stderr`.
- **No file.** Reproducing a file logger here would put back the duplicate logger the
  facade exists to remove, and would let a broken installation look healthy.

`verify_logging` — first in the [[Verification Suite]], since everything after it logs —
checks the wiring, every calling shape, caller attribution read back from the file, the
format policy, the two gates, one record per exception, and this fallback. It does **not**
skip when the submodule is absent: granary is required.

## Usage

```matlab
mabr.log.vprintf(1,'Saving %s (%.1f MB)',fn,mb)       % format string, with values
mabr.log.vprintf(1,me.message)                        % no values: literal, '\' and '%' survive
mabr.log.vprintf(0,1,'Timing loop-back not detected') % critical, in red

try
    riskyThing();
catch me
    mabr.log.vprintf(0,1,me)                          % one record, attributed here
end

global GVerbosity GLogVerbosity
GVerbosity    = 0;        % quiet console ...
GLogVerbosity = Inf;      % ... full record in the file (the default)

[p,dir] = mabr.log.logFile();                         % flushed; attach p to a bug report
winopen(dir)

[ok,why] = mabr.log.configure();                      % after fetching the submodule:
if ~ok, mabr.log.configure('-reset'); end
```

Moving the log directory off a read-only share (persisted in the `MABR` preference group):

```matlab
granary.setLogDir('D:\rig-logs')     % '' clears the override
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.log.StimgenLogSink|mabr.log.StimgenLogSink-Class-Reference]] — stimgen's messages, routed in
- [[mabr.Config|mabr.Config-Class-Reference]] — `root` and `errorLogDir`
- [[Troubleshooting]] — reading the log
- [[Installation]] — fetching the submodules
- [[Verification Suite]] — `verify_logging`
- [[Developer Guide]], [[Architecture]]
- [granary](https://github.com/dstolz/granary) — `granary.printf`, `granary.config`, `granary.Level`, `granary.setLogDir`
