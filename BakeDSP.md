`BakeCore/Sources/BakeDSP`: about 9,000 lines of C++20 in about 50 kernel sources, plus headers in `include/BakeDSP/`. Built with `-O2` even in Debug, since unoptimised Stretch made debug bakes take minutes, and linked against Accelerate for vDSP.

## Contents

- One kernel per node family, for example `Filters.cpp`, `Distortion.cpp`, `Looper.cpp`, `Feedback.cpp`, `WavetableFactory.cpp`, `TemporalShatter.cpp`. The conventions are on the [DSP engine](DSP-engine-C) page.
- Shared machinery: `Modulation.h`, `Oversampling.h`, `TimeMap.h`, `Stft.h`, `Fft.h`, `LinearPhase.h`, `Analysis.h`.
- `Vendor/`: Signalsmith Stretch and Linear (MIT); see the [licensing policy](Licensing-policy).

## Rules

`noexcept`, no allocation in per-sample loops, [chunk invariance](Chunk-invariance), [the bang convention](Bang-trigger-convention), and the randomness rule (from the absolute frame, never a stepped generator). The contributor contract is the node development spec.

## Tests

Kernels are tested through BakeRenderTests: known answers, chunk-777 invariance, extremes stay finite, and golden fingerprints (`ModulationGoldenTests`).

Used by: [BakeRender](BakeRender).
