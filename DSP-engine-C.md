`BakeCore/Sources/BakeDSP` holds every CPU kernel, in C++20 under `namespace bake::dsp`, with public headers in `include/BakeDSP/` and an umbrella `BakeDSP.h`. Swift calls them through C++ interop from the [render engine](Render-engine)'s processors.

## Kernel shape

A kernel renders one channel, or one node, for one chunk:

```cpp
void renderX(XState* state, const XControls& controls, const float* input,
             std::size_t inputFrames, float* output, std::size_t frameOffset,
             std::size_t count) noexcept;
```

- **State** carries everything between chunks, so a render in chunks of 777 equals one whole render ([chunk invariance](Chunk-invariance)).
- **Controls** are `ParameterSignal`s (`Modulation.h`): a base value, range and scale, plus an optional full-length modulation buffer scaled by the Page 2 trim ([modulation signal](Modulation-signal)). `valueAt(frame)` reads either. `ControlInput` is a wired control pin such as a trigger.
- **Input** is often the whole channel, so time-shifting nodes can read anywhere; output is this chunk.
- **The RAW bar**: no node has a time budget, so kernels reach for lookahead, whole-file analysis, zero-phase passes and high ceilings. The contributor skill's *Real-time policy* rejects plain real-time ports; the `bake-node-auditor` skill vets nodes against it.
- **Rules**: `noexcept`; no allocation in per-sample loops (NFR-4, a review check); non-finite input reads as silence; randomness comes from the absolute frame or a counter-based hash, never a generator advanced per call (D-024).

## Shared machinery

| Header | What it gives kernels |
|---|---|
| `Modulation.h` | `ParameterSignal`, `ControlInput`, `modulatedOr`, `choiceAt` |
| `Oversampling.h` | Oversampled shapers, including stateful ones (`renderOversampledStateful`) |
| `TimeMap.h` | `TimeMapPath`: reading the input at other times with crossfaded jumps (Looper, Stutter, Beat Repeat, Half Time, Step FX) |
| `Stft.h`, `Fft.h` | STFT analysis/resynthesis; vDSP FFT with the portable radix-2 kept as the reference |
| `LinearPhase.h` | FIR design for linear-phase Filters |
| `Analysis.h` | Card summaries: envelopes and spectrograms |

**Signalsmith Stretch** (vendored in `Vendor/`, MIT) does time-stretching and pitch for Stretch and Half Time. See the [licensing policy](Licensing-policy) and `THIRD_PARTY_NOTICES.md`.

## Conventions every node follows

- [The bang convention](Bang-trigger-convention) for triggers.
- [Saved sound never changes](Saved-sound-never-changes): a kernel change that alters old patches needs a frozen default.
- [Feedback loops](Feedback-loop) only accept kernels listed in `NodeCatalog.isCausal`.

The full contract for contributors is the node development spec. Every node is listed in the node catalog.

Related: [BakeDSP module](BakeDSP), [GPU engine](GPU-engine-Metal).
