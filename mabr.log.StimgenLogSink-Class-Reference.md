# `mabr.log.StimgenLogSink` Class Reference

Member-by-member reference for the small class that makes a MABR session write **one**
log:
[+mabr/+log/StimgenLogSink.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Blog/StimgenLogSink.m).

It forwards stimgen's messages into [[mabr.log|mabr.log-Class-Reference]] — and so into
granary, MABR's logger. Read that page first for how logging works.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [What problem it solves](#what-problem-it-solves)
- [Methods](#methods)
- [The `emit` contract](#the-emit-contract)
- [A pass-through, now that the contracts agree](#a-pass-through-now-that-the-contracts-agree)
- [Attribution: why it is a registered facade](#attribution-why-it-is-a-registered-facade)
- [Verbosity](#verbosity)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`*` marks an abstract member.

```mermaid
classDiagram
    class LogSink {
        <<abstract, stimgen, handle>>
        +emit(level, red, msg, args)*
        +isEnabled(level)
    }

    class StimgenLogSink {
        +emit(level, red, msg, args)
    }

    LogSink <|-- StimgenLogSink
    StimgenLogSink ..> vprintf : mabr.log.vprintf(level, red, msg, args{:})
    vprintf ..> granary : granary.printf
    App ..> StimgenLogSink : installs at startup
    stimgen_util_vprintf ..> LogSink : isEnabled, then emit
```

Before and after:

```mermaid
flowchart TB
    subgraph BEFORE["without the sink"]
        S1["stimgen.util.vprintf"] --> F1["stimgen's own daily file<br/>under tempdir"]
        M1["mabr.log.vprintf"] --> F2[".error_logs/"]
    end
    subgraph AFTER["with the sink installed"]
        S2["stimgen.util.vprintf"] --> SK[StimgenLogSink.emit]
        SK --> M2["mabr.log.vprintf"]
        M2 --> G["granary.printf"]
        G --> F3["console + .error_logs/<br/>one log per session"]
    end
```

## Inheritance

```matlab
classdef StimgenLogSink < stimgen.LogSink
```

> ⚠️ **This class can only load where the optional submodule is on the path**, because its
> superclass is stimgen's. `mabr.ui.App` installs it inside a `try`, guarded on
> `mabr.stim.stimgenAvailable`; an older submodule checkout without the seam simply keeps
> stimgen's own logger.

## What problem it solves

stimgen ships its own logger — console plus a daily file under `tempdir` — which left a
MABR session writing **two log files describing one experiment**, in two places.

stimgen's `LogSink` seam exists for exactly this. `mabr.ui.App` installs one of these at
startup through `stimgen.util.logSink`, after which every `stimgen.util.vprintf` call
lands in `mabr.log.vprintf` — same console, same `.error_logs/` file — and stimgen writes
nothing of its own.

## Methods

| Method | What it does |
|---|---|
| `emit(~,level,red,msg,args)` | Forward one stimgen log message to `mabr.log.vprintf` |

`isEnabled` is inherited unchanged from `stimgen.LogSink`. That is the whole class.

## The `emit` contract

stimgen's side of the seam fixes three things, and each shapes the implementation:

**`msg` arrives raw.** It may be a `char`, a `string`, an `MException`, or a struct
carrying `.message`. `args` is a `1×N` cell of format values, and **`{}` means `msg` is
literal text, not a format string** — so `ME.message` or `'C:\new\data.mat'` survives
instead of being mangled by its own `%` and `\n`.

**`level < 0` is log-only** — record it, do not print it. `mabr.log.vprintf`'s `-1` level
already means exactly that, so the level is passed through untranslated.

**`emit` must never throw.** stimgen logs from inside `catch` blocks, and an exception
raised while reporting an exception destroys the report — stimgen would fall back to its
own logger, defeating the sink. The body is wrapped in a `try` whose `catch` is
deliberately silent.

What `emit` does with each shape:

| `msg` | Forwarded as |
|---|---|
| `MException` | `mabr.log.vprintf(level,red,msg)` — granary writes identifier, message, stack and causes as **one record** |
| struct with `.message` | its `.message`, then as text below |
| struct without `.message` | dropped |
| `char` / `string` | `mabr.log.vprintf(level,red,char(msg),args{:})` |

## A pass-through, now that the contracts agree

The sink used to force every message through `'%s'`. MABR's old logger read **every**
message as a printf format, stimgen hands literal text when there are no values, and a
message had to be escaped to survive its own backslashes.

granary, which now sits behind `mabr.log.vprintf`, applies the **same rule stimgen does**:
with values `msg` is a format string, with none it is literal text (`granary.format`). The
two contracts agree, so `emit` forwards `msg` and `args` straight through and the
workaround is gone.

## Attribution: why it is a registered facade

granary credits each log line to the frame that raised it, skipping its own package and any
front door the host names. `mabr.log.configure` names two: `'vprintf.m'` and
`'StimgenLogSink.m'` (granary's `FacadeFiles`). Unnamed, this class's `emit` would be
recorded as the origin of every stimgen message, at one fixed line. Named — and with
`'vprintf.m'` matched by filename, which also covers stimgen's own
`+stimgen/+util/vprintf.m` — a stimgen message is attributed in the log to the **stimgen
code that raised it**.

## Verbosity

Both packages read the same global `GVerbosity`, so the console needs no work here: a
message suppressed for one logger is suppressed for the other.

> ⚠️ **The gate that decides a stimgen message is stimgen's, and it reads only
> `GVerbosity`.** `stimgen.util.vprintf` asks the installed sink's `isEnabled(level)`
> *before* calling `emit`, and this class inherits the default, which is stimgen's own
> `level <= GVerbosity` gate. So a stimgen message above the **console** verbosity never
> reaches `emit` — and granary's separate file gate, `GLogVerbosity`, never sees it. MABR's
> own messages go to the file regardless of `GVerbosity`; stimgen's go only when the console
> would show them too. Level `-1` (log-only) always passes, since `-1 <= GVerbosity`. The
> class's own header comment suggests otherwise; this is what the code does.

| Level | Meaning |
|---|---|
| `-1` | Log only, do not print |
| `0` | Critical |
| `1` | Generally useful information (`GVerbosity` default) |
| `2` | Helpful for debugging |
| `3` | Lots of detail |
| `4` | Per-iteration trace |

## Usage

Normally automatic — `mabr.ui.App`'s constructor does it:

```matlab
if mabr.stim.stimgenAvailable()
    stimgen.util.logSink(mabr.log.StimgenLogSink());
end
```

Afterwards, anything stimgen logs appears in MABR's console output and in
`.error_logs/`:

```matlab
global GVerbosity; GVerbosity = 2;
stimgen.util.vprintf(2,'building bank');   % -> mabr.log.vprintf -> granary
edit(mabr.log.logFile())                   % the line, attributed to the caller

stimgen.util.logSink([]);                  % back to stimgen's own logger
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.log|mabr.log-Class-Reference]] — `vprintf`, `configure`, `logFile`, `granaryAvailable`
- [[mabr.ui.App|mabr.ui.App-Class-Reference]] — where it is installed
- [[Designing Stimuli]] — the rest of the stimgen seam
- [[Troubleshooting]] — where the log file is
- [stimgen wiki: Serialization and Conventions](https://github.com/dstolz/stimgen/wiki/Serialization-and-Conventions) — the `LogSink` contract
