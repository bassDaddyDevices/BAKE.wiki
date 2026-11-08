`BakeCore/Sources/BakeRender`: about 3,900 lines of Swift with C++ interop on, in about 57 files.

## Contents

- `RenderEngine.swift`: `RenderRequest`, `RenderResult`, `RenderProgress` and `render(_:progress:)`; chooses each step's processor. See the [render engine](Render-engine).
- `BufferPool.swift`: the shared unified-memory buffers ([zero-copy buffer](Zero-copy-buffer)).
- `StepProcessor.swift` and one `*Processor.swift` per node kind, each wiring a plan step's parameters and buffers to a [C++ kernel](BakeDSP) or a [Metal kernel](BakeGPU).
- `ParameterSignals.swift`: builds `bake.dsp.ParameterSignal` and `ControlInput` values from a step.
- Files: `AudioSourceProcessor` reads and resamples sources; `PrintProcessor` writes WAVs (16, 24, 32-bit float) and the embedded patch; `AssetInfoReader`, `WaveformReader`, `WavetableChunk`.
- `NodeAnalyzer.swift`: card summaries.
- `RenderError.swift`.

## Tests

`BakeCore/Tests/BakeRenderTests`, the biggest suite: every node's known answers and chunk invariance, golden fingerprints, the chain and custom-node renders, edge cases, requirements, and the long tests (`BAKE_LONG_TESTS=1`).

Uses: [BakeGraph](BakeGraph), [BakeDSP](BakeDSP), [BakeGPU](BakeGPU). Used by: [BakeSession](BakeSession). Flow: [bake](Bake-flow).
