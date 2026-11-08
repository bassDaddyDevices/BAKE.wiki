`RenderEngine.render(_:progress:)` in `BakeCore/Sources/BakeRender/RenderEngine.swift` runs a `RenderPlan` from the [compiler](Graph-compiler) and returns the finished files and, optionally, a summary of what every node produced.

```mermaid
sequenceDiagram
    participant S as BakeSession
    participant E as RenderEngine
    participant P as BufferPool
    participant X as StepProcessors
    S->>E: RenderRequest(plan, asset URLs, folders)
    E->>E: memory budget check (75% of RAM)
    E->>P: one shared MTLBuffer per slot
    loop each step (or each loop block)
        E->>X: process(frames) chunk by chunk
        X->>P: read inputs, write outputs
    end
    E->>E: summaries, then move files into place
    E-->>S: RenderResult(outputs, summaries)
```

## Pieces

- **`RenderRequest`**: the plan, resolved asset URLs, output folders, `chunkFrames` (65,536 by default), whether to collect summaries, and the patch to embed in each WAV.
- **`BufferPool`** (`BufferPool.swift`): one shared `MTLBuffer` per planned slot in unified memory. The CPU engine reads `channel(_:of:)` pointers and the GPU engine `metalBuffer(for:)`, the same bytes ([zero-copy buffer](Zero-copy-buffer)). Planar layout: channel *c* is floats `[c·frames, (c+1)·frames)`.
- **`StepProcessor`** (`StepProcessor.swift`): one per step, chosen by kind in `RenderEngine`. `process(frames:)` is called with consecutive chunks, then `finish()`, or `discard()` if the render stops. Most processors call a [C++ kernel](DSP-engine-C); Resonator, Residual Explosion and Fractal Filter run on [Metal](GPU-engine-Metal).
- **Feedback loops**: a `RenderLoop`'s steps run in lockstep, every step for one block before the next, with blocks no longer than the loop's delay ([feedback loop](Feedback-loop)).
- **Multicore** (`Parallel.swift`): a step may split its work across every core, but only into pieces that write disjoint output and read finished input. Stateless kernels split by frame range and stateful ones by channel, so the bits are the same at any core count ([chunk invariance](Chunk-invariance)). Tests pin core counts with `overrideCoreCount`.
- **Node memory** (`NodeMemory.swift`): before allocating scratch that grows with the file or a setting (whole-file buffers, delay tables, partial tables), a node checks it against half of physical memory, and stops with `insufficientMemory` and a byte count instead of exhausting the machine mid-bake.
- **Summaries** (`NodeAnalyzer.swift`): when asked, each output pin's waveform envelope (160 slices) and spectrogram (160 × 48), or a control signal's first seconds in detail, for the cards.

## Guarantees

- **All or nothing**: files are written to hidden temporary names and moved into place only when every step succeeds. A failure or cancellation leaves the folder as it was (`RenderGuaranteesTests`, `EdgeCaseTests`).
- **Deterministic and [chunk-invariant](Chunk-invariance)**: the same plan renders byte-identical output at any chunk size.
- **Memory**: a plan needing more than 75% of physical memory is refused (`RenderError.insufficientMemory`). The 10-minute v1 chain peaks at about 1.1 GB (`LongBakeTests`).
- **Progress** rises steadily to 1, weighted by frames; **cancellation** is checked between chunks.

Errors (`RenderError.swift`): unreadable or missing assets, unsupported nodes, GPU unavailable, insufficient memory, failed writes. `BakeSession` turns them into card messages.

Related: [BakeRender module](BakeRender), [Bake flow](Bake-flow).
