Everything in BAKE is offline, so every node's output length is known before rendering ([RAW](Resampling-Audio-Workstation-RAW)). Each node declares a `LengthRule` in the catalog (`BakeGraph/Catalog/NodeDefinition.swift`), and `SignalResolver` applies them in schedule order.

| Rule | Meaning | Example |
|---|---|---|
| `asset` | The source file, resampled, cropped and looped | Audio |
| `sameAsInput(pin)` | As long as an input | Filters, Bake |
| `scaledInput(pin, by:)` | An input × a parameter | Stretch (Ratio), Temporal Shatter |
| `extendedInput(pin, bySeconds:)` | An input plus a tail | Feedback |
| `longestInput` | The longest input | Mixer |
| `followsConsumers` | As long as whatever it feeds | LFO, Clock, Envelope |
| `looped(pin)` | From `LooperPlan` (Once mode), else the input | Looper |
| `generated(frameSize:count:)` | Frames × count | Wavetable nodes |
| `seconds(param)` | A set duration | Single Cycle in Length mode |
| `byChoice(param, …)` | Picks a rule by a choice | Single Cycle's Mode |
| `adjusted(pin)` | The input, trimmed and padded (`AdjustedPlan`) | Utility |
| `convolved(pin, ir:)` | The input convolved with an IR input, or with itself when that's unwired (`ConvolverPlan`) | Convolver |

Lengths drive buffer sizes, the card's length row (amber when very long), and the [WAV size check](Graph-compiler).

Related: [graph compiler](Graph-compiler), node catalog.
