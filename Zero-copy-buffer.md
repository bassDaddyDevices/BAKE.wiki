## Definition

A **zero-copy buffer** is a contiguous block of `Float` samples allocated once, at graph-compile time, and handed between layers by pointer rather than copied. On Apple Silicon, a Metal buffer created with `.storageModeShared` is visible to CPU and GPU at the same address, so even GPU passes need no copy. Source: archived blueprint §5.1.

## Why it matters

A 10-minute 48 kHz stereo file is ~230 MB as `Float`. Copying it at every node boundary would dominate render time and memory. The rules below keep that from happening safely.

### Rules

1. **Plan, then allocate.** The [Graph compiler](Graph-compiler) computes every buffer's size and lifetime up front and allocates from a buffer pool. Buffers whose producer has no remaining consumers are returned to the pool (liveness-based reuse).
2. **No allocation in DSP loops.** No heap allocation, resizing, locks, or Objective-C/Swift reference counting inside per-sample loops.
3. **Scoped pointers only.** Pointers obtained from Swift `withUnsafe…BufferPointer` are valid only inside the closure. C++ code must never store them past the call.
4. **Explicit ownership across the C++ boundary.** C++ types that own memory are imported as non-copyable (`SWIFT_NONCOPYABLE`) or reference types (`SWIFT_SHARED_REFERENCE`), never as implicitly copyable values — a Swift copy of an owning C++ value causes a double free.
5. **Every render buffer is a shared `MTLBuffer`.** The render engine's pool allocates all planned buffers with `.storageModeShared`, so C++ kernels (via `contents()`) and Metal kernels (via `setBuffer`) work on the same memory. CPU code reads a buffer a GPU step wrote only after that command buffer completes (D-011).
6. **Length-changing nodes get new buffers.** Nodes like Stretch output a different length than they input, so they cannot process in place; the compiler plans a separate output buffer.
7. **Chunk when it doesn't fit.** Any stage whose scratch size scales with (bands × samples) must process in chunks with carried state ([GPU engine — kernel rules](GPU-engine-Metal#kernel-rules)).

## Where it lives

Buffer planning: [Graph compiler](Graph-compiler). C++ boundary: [DSP engine](DSP-engine-C). GPU: [GPU engine (Metal)](GPU-engine-Metal).

## Related

- [Resampling Audio Workstation](Resampling-Audio-Workstation-RAW)

## See also

[Render engine](Render-engine) (`BufferPool`), [GPU engine](GPU-engine-Metal), [BakeRender](BakeRender).
