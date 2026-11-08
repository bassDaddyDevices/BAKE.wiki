`BakeCore/Sources/BakeGPU`: about 1,200 lines. `GPUContext.swift` (the device, queues and shared buffers), one Swift host type per kernel (`ResonatorKernel`, `ResidualExplosionKernel`, `FractalFilterKernel`, `OtftKernel`, `ResynthesisSineKernel`, `OversamplingFilter`, `ResonatorTuning`), and `Shaders/` (`Resonator.metal`, `ResidualExplosion.metal`, `FractalFilter.metal`, `OtftCompressor.metal`, `ResynthesisSines.metal`, `Scale.metal`).

How it fits the engine, and the parity and determinism rules: [GPU engine](GPU-engine-Metal).

## Tests

`BakeCore/Tests/BakeGPUTests`: each kernel against its CPU reference, plus the context.

Used by: [BakeRender](BakeRender).
