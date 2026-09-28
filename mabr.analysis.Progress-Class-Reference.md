# `mabr.analysis.Progress` Class Reference

A minimal console progress counter for the long loops in offline analysis. It stands in
for the File Exchange `parfor_progress`:
[+mabr/+analysis/Progress.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Banalysis/Progress.m).

Read [[Offline Analysis Classes]] first. This page covers the class member by member.

## Table of contents

- [Class diagram](#class-diagram)
- [Why it exists](#why-it-exists)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`$` marks a static member and `#` a private one.

```mermaid
classDiagram
    class Progress {
        <<handle>>
        +Total = 0
        +Count = 0
        +Message
        +Enabled = true
        #Width
        #Started
        #Done
        +Progress(total, message, enabled)
        +step(n)
        +close()
        +delete()
        #draw()
        #erase()
        +duration(seconds)$
    }

    Session ..> Progress : parse / segment / reject / detect / estimateThresholds
```

## Why it exists

The legacy pipeline reported progress with `parfor_progress`, a File Exchange download
that uses a temporary file. `mabr.analysis` has no File Exchange dependencies, so it uses
this class instead. There is no temp file and no path dependency, and it prints nothing
when switched off.

Three design points:

- **`Progress(n, msg, false)` is a no-op object.** A caller writes the same three lines
  whether or not the user asked for output. `mabr.analysis.Session` passes its own
  `Verbose` flag here.
- **It is never needed for correctness.** Delete every call and the analysis is
  unchanged.
- **It writes with `fprintf` directly rather than through the logger.** It redraws its
  counter in place with backspaces, which a line-oriented logger cannot do. It is one of
  the deliberate direct `fprintf` users in `+mabr` (see [[mabr.log|mabr.log-Class-Reference]]).

## Properties

### `SetAccess = private`

| Property | Default | Meaning |
|---|---|---|
| `Total` | `0` | Steps expected |
| `Count` | `0` | Steps taken so far, capped at `Total` |
| `Message` | `""` | Text shown before the bar |
| `Enabled` | `true` | `enabled && total > 0`. A zero-step progress bar prints nothing |

### Private

`Width` (characters printed by the last redraw, so they can be erased), `Started` (a
`tic` value), `Done`.

## Methods

| Method | What it does |
|---|---|
| `Progress(total, message, enabled)` | Starts a new line and draws `message [          ] 0/total`. Defaults: `0`, `""`, `true` |
| `step(n)` | Advances by `n` (default `1`) and redraws the 20-character bar |
| `close()` | Replaces the bar with `message: count/total done in <duration>`. Safe to call more than once |
| `delete()` | Calls `close()`, so a counter going out of scope still finishes its line |

## Static methods

| Method | What it does |
|---|---|
| `s = duration(seconds)` | Human-readable elapsed time: `"1.2 s"`, `"3 m 04 s"`, `"1 h 02 m"` |

## Usage

```matlab
p = mabr.analysis.Progress(numel(files), "Reading files", verbose);
for k = 1:numel(files)
    % ... work ...
    p.step();
end
p.close();
```

## See also

- [[Class-Reference]]: every other class, indexed by package
- [[Offline Analysis Classes]]: the package it serves
- [[mabr.analysis.Session|mabr.analysis.Session-Class-Reference]]: the main caller (`Verbose`)
- [[mabr.log|mabr.log-Class-Reference]]: the logger it deliberately bypasses
