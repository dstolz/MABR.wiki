# `mabr.compute.PublishBuffer` Class Reference

Member-by-member reference for the abstract base of MABR's three compute-worker buffers — a
double-buffered, memory-mapped table with one writer and any number of readers in other
processes:
[+mabr/+compute/PublishBuffer.m](https://github.com/dstolz/MABR/blob/master/%2Bmabr/%2Bcompute/PublishBuffer.m).

Read [[Compute Workers]] first for where the buffers sit.

## Table of contents

- [Class diagram](#class-diagram)
- [The discipline: two halves, `Half`, `Seq`](#the-discipline-two-halves-half-seq)
- [Halves are encoded in the shape](#halves-are-encoded-in-the-shape)
- [Properties](#properties)
- [Methods](#methods)
- [Abstract and protected methods](#abstract-and-protected-methods)
- [Errors](#errors)
- [Writing a subclass](#writing-a-subclass)
- [See also](#see-also)

## Class diagram

`#` marks a protected or private member, `$` a static one.

```mermaid
classDiagram
    class PublishBuffer {
        <<abstract handle>>
        +File
        +Writable
        #Map
        #WriteSeq
        #WriteHalf
        +PublishBuffer(file, format, writable)
        +zero()
        +publish(payload)
        +seq()
        +read()
        #writeHalf(half, payload)*
        #readHalf(half)*
        #assert_writable()
        #rows(half, m, n)
        #ensure_file(ffn, expectBytes)$
        #format_bytes(fmt)$
    }
    class LiveBuffer
    class MetricBuffer
    class RequestBuffer

    PublishBuffer <|-- LiveBuffer : DSP worker to client
    PublishBuffer <|-- MetricBuffer : metrics worker to client
    PublishBuffer <|-- RequestBuffer : client to both workers
```

`*` marks an abstract method the subclass supplies.

## The discipline: two halves, `Half`, `Seq`

The flip-and-recheck is the subtle part, so it lives in one place.

- The file holds **two copies (halves)** of every payload field plus a two-word header:
  `Seq` and `Half`, both `uint32`.
- **The writer** fills the **idle** half, then flips `Half` to name it, then bumps `Seq` —
  in that order.
- **A reader** reads `Seq`, reads the half `Half` names, and reads `Seq` again. If `Seq`
  moved, the writer published (possibly twice) underneath it and the payload may be torn:
  the reader retries, up to three times, then gives up with `[]` and keeps what it had.
  One poll of staleness costs nothing.

```mermaid
sequenceDiagram
    participant W as Writer
    participant F as File (Seq, Half, halves 0/1)
    participant R as Reader

    W->>F: write payload into idle half
    W->>F: Half = idle
    W->>F: Seq = Seq + 1
    R->>F: s1 = Seq
    R->>F: read half named by Half
    R->>F: s2 = Seq
    Note over R: s1 == s2: keep payload<br/>s1 ~= s2: torn, retry
```

> 🔑 **The `Seq` re-check is the correctness guarantee**; it covers every field read
> between the two, halved or not. **The halves are the fast path**: in steady state the
> writer and the reader never touch the same bytes, so a complete read succeeds first
> time. `Seq` is compared for equality only, so wrapping at 2³² is harmless.

This is the relationship [[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]] has
with its files — a `memmapfile` over a size-checked file, one side writable and the other
read-only — applied to a table that changes **wholesale** rather than a stream that
appends.

`seq()` is the cheap question a consumer asks every poll: it compares the result with the
last `Seq` it drew before paying for a `read()`. It is also what the compute watchdog
watches — a worker publishes every cycle, so a `Seq` that stops moving is the one thing a
wedged worker and a live one do not share.

## Halves are encoded in the shape

Never in a third dimension:

| Per-half shape | Stored as | Half `h` owns |
|---|---|---|
| matrix `[m × n]` | `[2m × n]` | rows `h*m+1 : (h+1)*m` |
| column `[m × 1]` | `[m × 2]` | column `h+1` |

Readers **index** the field rather than copying it. `memmapfile` subscripting is lazy, so a
poll touches the rows it asks for and not the file — which is what lets the ~17 MB
[[mabr.compute.LiveBuffer|mabr.compute.LiveBuffer-Class-Reference]] be read twenty times a
second.

## Properties

| Property | Access | Meaning |
|---|---|---|
| `File` | `SetAccess = immutable` | The backing file |
| `Writable` | `SetAccess = immutable` | Opened with the pen, or read-only |
| `Map` | protected | The `memmapfile` (`Repeat = 1`) |
| `WriteSeq`, `WriteHalf` | private | Writer-side cache, so `publish` never reads the header back |

## Methods

| Method | Side | What it does |
|---|---|---|
| `PublishBuffer(file,format,writable)` | — | `format` is the subclass's payload fields as a `memmapfile` Format cell (`{type dims name; …}`), each already shaped for two halves. The header is prepended here. Creates or recreates the file at exactly the right size, then maps it. `writable` defaults to `false` |
| `zero()` | writer | Reset `Seq` and `Half` to 0. A fresh worker must not leave a previous session's last publish where a reader could take it for new. The three subclasses override it to zero their per-half `Info` words too |
| `publish(payload)` | writer | Write `payload` into the idle half and make it current. Returns the new `Seq` |
| `seq()` | reader | The current `Seq`, as `double` |
| `read()` | reader | `[payload,seq]` — the current payload and its `Seq`, or `[]` and `-1` if three consecutive attempts were torn. A half the subclass's `readHalf` judges unpublished also comes back as `[]`, with the current `Seq` |

## Abstract and protected methods

| Method | What it does |
|---|---|
| `writeHalf(half,payload)` | **Abstract.** Store `payload`'s fields into half `0` or `1` |
| `readHalf(half)` | **Abstract.** Read them back as the same struct, or `[]` for a half that was never published or has a torn header |
| `assert_writable()` | Guard used by `zero` and `publish` |
| `rows(half,m,n)` | The row range of half `half` in a `[2m × *]` field, for its first `n` entries: `half*m + (1:n)` |
| `ensure_file(ffn,expectBytes)` | Static. Create (zero-filled, written in 1 MB chunks) or recreate a backing file of **exactly** the expected size. A stale file left by another layout would be mapped as-is and read as nonsense; a size mismatch is logged and the file rebuilt. Same rule as `RingBuffer.ensure_file` |
| `format_bytes(fmt)` | Static. Total size of a Format cell in bytes |

## Errors

| Identifier | Raised by |
|---|---|
| `mabr:compute:PublishBuffer:readOnly` | `zero` or `publish` on a buffer opened read-only |
| `mabr:compute:PublishBuffer:cannotOpenFile` | `ensure_file`, when the backing file cannot be created |

## Writing a subclass

The three concrete buffers show the pattern; a fourth would follow it.

```matlab
classdef MyBuffer < mabr.compute.PublishBuffer
    methods
        function obj = MyBuffer(file,writable)
            fmt = {'double',[4 2],'Info'; 'double',[2*10 3],'Rows'};  % two halves each
            obj@mabr.compute.PublishBuffer(file,fmt,writable);
        end
    end
    methods (Access = protected)
        function writeHalf(obj,h,s)
            obj.Map.Data.Info(1,h+1) = size(s.Rows,1);
            obj.Map.Data.Rows(obj.rows(h,10,size(s.Rows,1)),:) = s.Rows;
        end
        function s = readHalf(obj,h)
            n = obj.Map.Data.Info(1,h+1);
            s = struct('Rows',obj.Map.Data.Rows(obj.rows(h,10,n),:));
        end
    end
end
```

A writer calls `zero()` once, then `publish(s)` each cycle; a reader polls `seq()` and
calls `read()` only when it has moved.

## See also

- [[Class-Reference]] — every other class, indexed by package
- [[Compute Workers]] — the subsystem in prose
- [[mabr.compute.LiveBuffer|mabr.compute.LiveBuffer-Class-Reference]], [[mabr.compute.MetricBuffer|mabr.compute.MetricBuffer-Class-Reference]], [[mabr.compute.RequestBuffer|mabr.compute.RequestBuffer-Class-Reference]] — the three layouts
- [[mabr.compute.ComputeEngine|mabr.compute.ComputeEngine-Class-Reference]] — the client side of all three
- [[mabr.acq.RingBuffer|mabr.acq.RingBuffer-Class-Reference]] — the same memmap relationship, for a stream
- [[mabr.Config|mabr.Config-Class-Reference]] — the file paths and the `MaxCompute*` sizes
