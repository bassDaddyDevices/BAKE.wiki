## Definition

A **Resampling Audio Workstation** loads whole audio files into memory, runs them through a compiled node graph **offline**, and writes the result to disk ("baking"). Nothing is streamed to an audio device while processing, so no node has a time budget.

| | Real-time DAW | BAKE (RAW) |
|---|---|---|
| Time budget | ~1–10 ms per 64–512-sample block | Unbounded |
| Data | Streaming blocks | Whole-file contiguous arrays |
| CPU use | Capped to avoid dropouts | Saturate all cores / GPU |
| Destination | Audio interface | File on disk |

Source: archived blueprint §1.1.

## Why it matters

Offline rendering makes expensive, high-quality processing practical: extreme time-stretch ratios, very steep linear-phase filters, 16–32× oversampling, large resonator banks, and global (whole-file) spectral analysis. It also enables **determinism** — the same document always bakes to the same bits (PRD NFR-2).

The trade-off is no live interaction with the processed sound: users tweak, bake, listen. Audition playback of an already-baked buffer is allowed; real-time graph evaluation is not (PRD §4).

## Where it lives

Every architectural choice follows from this: the [Graph compiler](Graph-compiler) plans whole-file buffers, the [DSP engine](DSP-engine-C) processes them in bulk, and the [Document format](Document-format-bake) stores baked caches.

## Related

- [Modulation signal](Modulation-signal) — modulation is offline too.
- [Zero-copy buffer](Zero-copy-buffer)
- [Architecture overview](Architecture-overview)

## See also

[Length rules](Length-rules) (every length known before rendering), [Bake flow](Bake-flow), [chunk invariance](Chunk-invariance).
