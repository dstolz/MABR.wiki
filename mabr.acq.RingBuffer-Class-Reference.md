# `mabr.acq.RingBuffer` Class Reference

Member-by-member reference for the memory-mapped buffer the recorded samples travel
through: [+mabr/+acq/RingBuffer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bacq/RingBuffer.m).

For the subsystem it belongs to, read [[Acquisition Engine]].

## Table of contents

- [Class diagram](#class-diagram)
- [Monotonic indices, physical storage](#monotonic-indices-physical-storage)
- [Properties](#properties)
- [Methods](#methods)
- [Private helpers](#private-helpers)
- [Errors](#errors)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`#` marks a private member, `$` a static one. Defaults are shown as `= value`.

```mermaid
classDiagram
    class RingBuffer {
        <<handle>>
        +Writable
        +MaxLength
        +WriteHead
        +BlockSeq
        +NumValid
        #mapSignal
        #mapTiming
        #mapHeader
        #CacheHead = 0
        #CacheSeq = 0
        +RingBuffer(cfg, writable)
        +reset()
        +writeFrame(sigFrame, timFrame)
        +readSignal(lo, hi)
        +readTiming(lo, hi)
        +readBlock()
        +readSignalAt(idx)
        +readTimingAt(idx)
        #assert_writable()
        #wrap_index(idx)
        #read_range(map, lo, hi)
        #ensure_file(ffn, makeData, expectBytes)$
    }

    worker_loop --> RingBuffer : the one writer
    Engine --> RingBuffer : read-only view
    compute_loop --> RingBuffer : read-only, one per compute worker
    extract_sweeps ..> RingBuffer : readTiming + readSignalAt
    Pipeline ..> RingBuffer : readBlock at finalization
    Config ..> RingBuffer : maxInputBufferLength + the three file paths
```

Three files, one writer, several readers:

```mermaid
flowchart LR
    W["worker_loop<br/>reset() + writeFrame()"] --> H["ring_header.dat<br/>write head + block seq"]
    W --> S["ring_signal.dat<br/>single, maxLen"]
    W --> T["ring_timing.dat<br/>single, maxLen"]
    H --> C["Engine / AcqController<br/>read-only"]
    S --> C
    T --> C
    H --> D["compute workers<br/>read-only"]
    S --> D
    T --> D
```

The files live in `Config.runtimeDir` (`.runtime_data/`), at the paths
`Config.signalBufferFile`, `timingBufferFile` and `headerFile`.

## Monotonic indices, physical storage

This is a **true circular buffer**, and the distinction that matters is:

- **`WriteHead` is a monotonic count**, not a physical index — samples written since the
  last `reset()`.
- **Physical position is `WriteHead mod MaxLength`**, and a write that straddles the end
  is split across the wrap.

Readers address samples by their **monotonic absolute index** and the buffer maps them
back. So a block longer than one lap is still read in chronological order; only the
newest `MaxLength` samples survive.

```mermaid
flowchart LR
    A["monotonic index<br/>e.g. 70,000,000"] -->|wrap_index| B["physical slot<br/>mod 2^26"]
    B --> C["memmap Data(slot)"]
```

The ring runs at the **device** rate (`Config.DACSampleRate`, 192 kHz by default) and holds
what the converter delivered, in converter units: no decimation, no filtering, and no
amplifier-gain correction, which `mabr.compute.Pipeline` applies downstream. In Test Mode
it holds the stimulus itself, copied in frame by frame; in a stimulation-only block it is
reset at the start and then left empty.

**Commands and state do not travel through here.** They are messages on parallel queues —
see [[mabr.acq.Cmd|mabr.acq.Cmd-Class-Reference]]. This is the one memory-mapped surface
retained from the legacy two-process design, replacing `input_buffer.dat` /
`input_timing.dat` plus the `BufferIndex` fields of `mabr_com.dat`. (The compute workers'
publish buffers are memory-mapped too, but they are a separate surface — see
[[mabr.compute.PublishBuffer|mabr.compute.PublishBuffer-Class-Reference]].)

## Properties

### `SetAccess = immutable`

| Property | Type | Meaning |
|---|---|---|
| `Writable` | `(1,1) logical` | Worker (`true`) or reader (`false`). Every mutator asserts on it |
| `MaxLength` | `(1,1) double` | `Config.maxInputBufferLength`: 2²⁶ samples, about 5.8 min at 192 kHz |

### `Dependent`

| Property | Meaning |
|---|---|
| `WriteHead` | Monotonic count of samples written this block (`0` = empty) |
| `BlockSeq` | Increments on every `reset()` — a block boundary a reader can detect |
| `NumValid` | Samples currently retained, `min(WriteHead, MaxLength)` |

On the writer, `WriteHead` and `BlockSeq` come from the private cache; on a reader, from
the header file. The header stores both as `uint32`.

### Private

`mapSignal`, `mapTiming`, `mapHeader` — the three `memmapfile` handles — plus a
**writer-side cache** of the header, `CacheHead` and `CacheSeq` (both `0` until seeded
from the header on disk at construction).

> 💡 **The cache is why `writeFrame` is cheap.** The hot path performs exactly one header
> write per frame and never reads the header back. At 192 kHz with `frameLength = 1024`
> that path runs about 190 times a second.

## Methods

| Method | Access | What it does |
|---|---|---|
| `RingBuffer(cfg,writable)` | — | Create (or recreate, if the wrong size) the three files and map them. `writable` defaults to `false` |
| `reset()` | writer | Mark a new block: clear the write head, bump `BlockSeq` |
| `writeFrame(sigFrame,timFrame)` | writer | Append one frame to both channels (cast to `single`), wrapping within the buffer. One header write per call |
| `readSignal(lo,hi)` / `readTiming(lo,hi)` | either | Slice a contiguous **monotonic** range `[lo hi]` as a column vector. With no arguments, everything retained |
| `readBlock()` | either | `[sig,tim]` — the whole retained block in chronological order (oldest surviving sample first); empty `single` when nothing was written |
| `readSignalAt(idx)` / `readTimingAt(idx)` | either | Read at arbitrary monotonic indices, **preserving the shape of `idx`** |

`readSignalAt` is how a sweep window is read and decimated in one call:
`mabr.metrics.extract_sweeps` hands it the onset plus a strided offset vector (the
decimation stride), once per newly completed sweep, and gets back exactly the samples the
analysis rate keeps. `mabr.compute.Pipeline.finalize` uses `readBlock` instead, since
finalization wants the whole block. `AcqController`'s Test Mode waveform comparison reads
through `readSignalAt` as well.

## Private helpers

| Method | Role |
|---|---|
| `assert_writable()` | Guard on every mutator |
| `wrap_index(idx)` | Map monotonic absolute indices to physical 1-based storage |
| `read_range(map,lo,hi)` | Read a contiguous monotonic range spanning at most one physical wrap |
| `ensure_file(ffn,makeData,expectBytes)` (static) | Create a binary file of the correct size and type if it is missing **or the wrong size** |

> ⚠️ **`ensure_file` checks the size, not just existence.** A stale file — left by a
> different `maxInputBufferLength`, or truncated by a crash or a full disk — would
> otherwise be memory-mapped as-is and produce out-of-range writes on the acquisition hot
> path. A wrong-size file is logged and recreated. The client (the `Engine`) normally
> creates the files before the worker opens them.

## Errors

| Identifier | When |
|---|---|
| `mabr:acq:RingBuffer:readOnly` | `reset` or `writeFrame` on a buffer opened read-only |
| `mabr:acq:RingBuffer:cannotOpenFile` | A backing file could not be created |

## Usage

```matlab
cfg = mabr.Config;

rb = mabr.acq.RingBuffer(cfg, true);      % worker side
rb.reset();
rb.writeFrame(sigFrame, timFrame);        % once per audio frame

rbc = mabr.acq.RingBuffer(cfg, false);    % reader side
n   = rbc.WriteHead;
tim = rbc.readTiming(max(1,n-19199), n);  % the last 0.1 s at 192 kHz

[sig,tim] = rbc.readBlock();              % everything retained, in order
```

Normally you never construct one: `mabr.acq.Engine` owns the client's read-only view
(`eng.RingBuffer`, and `eng.head()` for the write head), each compute worker opens its
own, and `mabr.acq.worker_loop` owns the writable one.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Acquisition Engine]] — the subsystem in prose
- [[mabr.acq.Engine|mabr.acq.Engine-Class-Reference]] — who owns the read-only view
- [[mabr.acq.worker_loop|mabr.acq.worker_loop-Class-Reference]] — the one writer
- [[mabr.compute.Pipeline|mabr.compute.Pipeline-Class-Reference]] — what reads it, live and at finalization
- [[mabr.metrics|mabr.metrics-Class-Reference]] — `extract_sweeps`, the incremental reader
- [[mabr.Config|mabr.Config-Class-Reference]] — `maxInputBufferLength` and the three file paths
