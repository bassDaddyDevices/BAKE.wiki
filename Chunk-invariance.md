The [render engine](Render-engine) processes each step in chunks (`RenderRequest.chunkFrames`, 65,536 by default) so progress and cancellation stay responsive. The rule: **the output is byte-identical whatever the chunk size.**

- Kernels keep everything that crosses a chunk boundary in their state struct: filter memories, phases, the last trigger level, timers, pass counters.
- Time is the absolute frame (`frameOffset + i`), never a count since the chunk began.
- Randomness comes from the absolute frame or a counter-based hash, not a generator stepped once per call (D-024).

Every node has a `chunksOf777MatchOneWholeRender`-style test (777 being an awkward size), and `ChainRenderTests.chunkSizeNeverChangesTheResult` checks whole patches. It's what makes [determinism](Graph-compiler) (NFR-2) hold.

Related: [DSP engine](DSP-engine-C), [BakeDSP](BakeDSP), [feedback loop](Feedback-loop).
