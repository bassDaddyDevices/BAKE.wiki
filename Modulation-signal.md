## Definition

A **modulation signal** is a full-length `Float` buffer rendered at the project sample rate by a control node (LFO, Envelope, Math, Clock, …). When it is wired to a spawned modulation pin, the receiving node computes, per sample:

```
linear:      effective = clamp(base + trim × mod[n] × (max − min), min, max)
exponential: effective = clamp(base × (max / min)^(trim × mod[n]),   min, max)
```

Frequencies (Filters cutoff, LFO rate) use the **exponential** scale so modulation moves in octaves; everything else is linear (D-015). In code this is `ParameterSignal::valueAt` in `BakeCore/Sources/BakeDSP/include/BakeDSP/Modulation.h`.

where `base` is the Page 1 knob value, `trim` is the pin's trim knob (−1…+1), `mod[n]` is the control value (nominally −1…+1), and `range` is the parameter's span. Decided in D-005.

### Choices, exact values, and seeing it (2026-10-18 → 10-20, D-022)

- **Choices modulate by option index:** the linear formula runs over 0…count−1 and rounds to the nearest option (`choiceAt`), so an LFO can switch a Filters Type or a Beat Repeat Grid per sample. C++ enums follow the catalog's option order.
- **Unmodulated means the exact value.** Kernels read a value that used to be fixed through `modulatedOr(signal, frame, exact)`: with nothing wired, the exact double is used, so saved patches render the same bits.
- **The lane.** A modulated control shows the band this formula can reach (trim × ±1) before a bake, and after one the range the baked signal actually swept, with a dot replaying its first 4 s (`ModulationRange` in `BakeCanvas/Views/ModulationLane.swift` mirrors `ParameterSignal`).

### Bangs (triggers)

A **bang** is a control signal **rising above 0.5**. Every trigger source (the Clock, Logic, an LFO square) can drive every trigger input.

- Inputs that react only to the moment of the bang (LFO **Reset**) use the rising edge alone; holding the signal high fires once.
- Inputs that also use the falling edge treat the signal as a gate (Envelope **Trigger** releases when it falls).
- Each node carries the previous sample in its render state, so a bang that lands exactly on a chunk boundary is seen once.
- There is no project tempo: anything that should follow a Clock is wired to it (design).

## Why it matters

- **One timebase.** Audio and control share a sample clock, so modulation is sample-accurate and deterministic.
- **No special runtime.** Control nodes are ordinary graph nodes; the [Graph compiler](Graph-compiler) orders them like any other.
- **Cost control.** Nodes may *read* modulation at a lower rate internally (e.g. recompute filter coefficients every 32 samples) as long as results stay deterministic. The signal itself is always full-rate.

**Pin types:** the compiler distinguishes `audio` pins (1–N channels) from `control` pins (mono). Wiring audio into a control pin is allowed (audio-rate modulation); wiring control into an audio input is rejected in v1.

**Length:** a control node's output spans the longest output of the nodes it feeds, so an LFO on a ×2 Stretch covers the stretched result (D-010, [Graph compiler](Graph-compiler#render-length)). Modulation is indexed in the consumer's *output* time.

## Where it lives

Produced by control nodes in the [DSP engine](DSP-engine-C); consumed via spawned pins from the [Dual-surface node](Dual-surface-node).

## Related

- Node catalog — Group C
- [Resampling Audio Workstation](Resampling-Audio-Workstation-RAW)

## See also

[Bang convention](Bang-trigger-convention) (triggers), [chunk invariance](Chunk-invariance), [DSP engine](DSP-engine-C) (`ParameterSignal`, `ControlInput`), [custom node](Custom-node) (modulating a custom node's controls).
