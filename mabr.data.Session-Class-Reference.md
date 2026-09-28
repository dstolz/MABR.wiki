# `mabr.data.Session` Class Reference

Member-by-member reference for the top-level acquisition session:
[+mabr/+data/Session.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bdata/Session.m).

For what the session's files contain, read [[Data Model and File Formats]].

## Table of contents

- [Class diagram](#class-diagram)
- [The empty-`OutputPath` convention](#the-empty-outputpath-convention)
- [Properties](#properties)
- [Dependent properties](#dependent-properties)
- [Methods](#methods)
- [The notebook is a handle, deliberately without a default](#the-notebook-is-a-handle-deliberately-without-a-default)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`<<handle>>` marks a handle class: every holder sees the same object.

```mermaid
classDiagram
    class Session {
        <<handle>>
        +Subject = struct('ID','')
        +Device = ''
        +DACSampleRate = 192000
        +ADCSampleRate = 12000
        +OutputPath = ''
        +Schedule
        +Blocks
        +StartTime
        +Notes
        +DecimationFactor
        +NumBlocks
        +Session(cfg)
        +addBlock(block)
        +noteRecord()
        +saveBlock(block, baseName)
    }

    Session o-- Block : Blocks
    Session --> Schedule
    Session --> SessionNotes : Notes, a shared handle
    Session ..> io : saveBlock -> writeABR
    AcqController --> Session : owns one
    App ..> Session : OutputPath, Subject, Notes at Start / Preview

    note for Session "The one handle class here; Block and Recording are values"
```

Where it sits:

```mermaid
flowchart LR
    App -->|Subject, Output, notes store| S[Session]
    App -->|buildSchedule| SCH[Schedule]
    SCH --> S
    AC[AcqController] --> S
    AC -->|assemble_blocks| B[Block]
    B -->|addBlock| S
    S -->|noteRecord| B
    AC -->|"io.writeABR, only if OutputPath"| F[".abr on disk"]
```

## The empty-`OutputPath` convention

An empty `OutputPath` means **record without saving**. That is not a degenerate case — it
is a feature the GUI is built on:

- **Preview** is the same code path as Start. `mabr.ui.App.onStart(true)` hands the
  controller a Session with an empty `OutputPath`, so blocks are still acquired,
  finalized, counted for artifacts, and pushed to the viewers through `BlockReady` — and
  nothing reaches disk.
- The output folder does not join the remembered history, and the Run panel carries a
  `PREVIEW (nothing is saved)` banner for as long as one is in flight.

The test lives in the **caller**. `mabr.ui.AcqController` checks `OutputPath` before
calling `mabr.data.io.writeABR` (and `writeStimLog`), and `BlockSaved` fires only when a
file was written.

> ⚠️ **`saveBlock` does not apply the convention itself.** It passes `OutputPath` straight
> to `mabr.data.io.writeABR`, which treats an empty folder as `pwd`. The controller does
> not call `saveBlock`; if you do, check `OutputPath` first.

## Properties

| Property | Type / default | Meaning |
|---|---|---|
| `Subject` | `(1,1) struct`, `struct('ID','')` | Subject metadata. `ID` drives the filename stem |
| `Device` | `(1,:) char`, `''` | ASIO device name, recorded for provenance |
| `DACSampleRate` | `(1,1) double`, `192000` | Overwritten from the `mabr.Config` the constructor is given |
| `ADCSampleRate` | `(1,1) double`, `12000` | Likewise |
| `OutputPath` | `(1,:) char`, `''` | Folder for `.abr` / `.stimlog` files. **Empty = record without saving** |
| `Schedule` | — | The `mabr.stim.Schedule` driving acquisition (untyped) |
| `Blocks` | `(1,:) mabr.data.Block` | Completed results, in the order they finished |
| `StartTime` | `(1,:) char` | When the session began; stamped by the constructor (`yyyy-MM-dd'T'HH:mm:ss`) |
| `Notes` | `mabr.data.SessionNotes` | The rig notebook — a **handle**, shared with whoever is displaying it. No property default; see [below](#the-notebook-is-a-handle-deliberately-without-a-default) |

## Dependent properties

| Property | Value |
|---|---|
| `DecimationFactor` | `DACSampleRate / ADCSampleRate` |
| `NumBlocks` | `numel(Blocks)` |

## Methods

| Method | What it does |
|---|---|
| `Session(cfg)` | Construct. With a `mabr.Config`, adopt its `DACSampleRate` / `ADCSampleRate`. Always stamps `StartTime` and gives the session a **fresh** `SessionNotes` store |
| `addBlock(block)` | Append a completed `mabr.data.Block` |
| `noteRecord()` | The notebook as a plain `1×N` struct array, ready to write into a data file. A `1×0` struct **with the right fields** when there is no valid store, so a Session built by hand in a test still produces a file offline code can read unconditionally |
| `saveBlock(block,baseName)` | Write one block with `mabr.data.io.writeABR(block,OutputPath,baseName)` and return the full path. `baseName` defaults to `Subject.ID` |

`noteRecord` is what the writers use: `AcqController` stamps each finalized `Block.Notes`
with it, and hands it to `writeStimLog` for a stimulation-only run.

It is a **handle** class, deliberately: it is the one long-lived object a run mutates, and
the controller, the app, and the viewers all need to see the same one. `Block` and
`Recording` are values for the opposite reason — a finalized result should not change
under anyone.

This replaces the session-level role `abr.ABR` played, minus the tangled
Buffer/back-reference model that went with it.

## The notebook is a handle, deliberately without a default

`Notes` holds a [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — the
**same** store whoever is displaying it holds, so the notes the operator has already taken
follow the session rather than starting over. `mabr.ui.App` owns the store (notes start
before a schedule does) and hands it in when it builds or reuses a controller.

> ⚠️ **It is deliberately given no property default.** A handle default is evaluated once at
> class load, and would then be the *same* store in every `Session` ever constructed. The
> constructor builds a fresh one instead.

Every file the session writes carries the whole log as of the moment it was written — see
[[mabr.data.io|mabr.data.io-Class-Reference]].

## Usage

```matlab
cfg = mabr.Config;

s = mabr.data.Session(cfg);          % StartTime stamped, fresh Notes store
s.Subject.ID = 'M42';
s.Device     = 'ASIO Fireface';
s.OutputPath = 'D:\data\M42';
s.Schedule   = sch;

s.Notes = notesStore;                % share the app's mabr.data.SessionNotes

blk.Notes = s.noteRecord();          % snapshot onto the block
s.addBlock(blk);
if ~isempty(s.OutputPath)
    ffn = s.saveBlock(blk);          % SUBJ_ID_42_... .abr
end

fprintf('%d blocks so far\n', s.NumBlocks);
```

Record without saving — what Preview does:

```matlab
s.OutputPath = '';                   % blocks still built and shown, nothing written
```

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[mabr.data.Block|mabr.data.Block-Class-Reference]] — what fills `Blocks`
- [[mabr.data.SessionNotes|mabr.data.SessionNotes-Class-Reference]] — the rig notebook in `Notes`
- [[mabr.data.io|mabr.data.io-Class-Reference]] — what `saveBlock` calls
- [[mabr.stim.Schedule|mabr.stim.Schedule-Class-Reference]] — the plan it carries
- [[mabr.ui.AcqController|mabr.ui.AcqController-Class-Reference]] — the owner
- [[mabr.Config|mabr.Config-Class-Reference]] — the rates it adopts
- [[Running an Experiment]], [[Data Model and File Formats]]
