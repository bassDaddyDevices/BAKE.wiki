Metal is a peer DSP engine, not a fallback (D-002 and later decisions). `BakeCore/Sources/BakeGPU` holds the host code and `Shaders/` the compute kernels.

| Kernel | Shader | Used by |
|---|---|---|
| `ResonatorKernel` | `Resonator.metal` | Resonator: a bank of tuned partials |
| `ResidualExplosionKernel` | `ResidualExplosion.metal` | Residual Explosion, with GPU oversampling (`OversamplingFilter`) |
| `FractalFilterKernel` | `FractalFilter.metal` | Fractal Filter's spectral mask |
| `OtftKernel` | `OtftCompressor.metal` | OTFT Compressor: a compressor per STFT bin (CPU reference, GPU follower) |
| `ResynthesisSineKernel` | `ResynthesisSines.metal` | Spectral Resynthesis's opt-in GPU oscillator bank (Engine: GPU, up to 16,384 partials) |
| — | `Scale.metal` | Shared scaling helpers |

## How it fits

- `GPUContext` (`GPUContext.swift`) is created once per app run, so pipelines compile once. If there's no GPU, renders fail with `RenderError.gpuUnavailable`.
- The [render engine](Render-engine)'s `BufferPool` makes every slot a shared `MTLBuffer`. GPU processors bind those buffers directly; there are no copies between engines ([zero-copy buffer](Zero-copy-buffer)).
- GPU processors `await` their command buffers, so a GPU step never blocks a thread.

## Rules

- **Parity with a CPU reference.** Each GPU kernel has a CPU version its tests compare against (`BakeGPUTests`). The Fractal Filter needed `#pragma METAL fp math_mode(safe)` and `contract(off)`, and CPU-supplied bin positions, to match.
- **Deterministic**: no atomics-order-dependent sums; the same plan gives the same bytes.
- **Chunk-invariant**, like every kernel ([chunk invariance](Chunk-invariance)).

Related: [BakeGPU module](BakeGPU), [DSP engine](DSP-engine-C).
