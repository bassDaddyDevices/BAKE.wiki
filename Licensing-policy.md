## Definition

BAKE is free software under the **GNU GPL, version 3**, and its author also sells signed builds (D-065). Third-party code linked into any BAKE target must therefore use a **permissive** license (MIT, BSD, Apache-2.0, zlib, or similar), so it can go into both. **Copyleft** licenses (GPL, LGPL, AGPL) are excluded from every target, branch and scheme: the author can't relicense other people's GPL code into the signed builds. Contributors agree to the same through the Contributor License Agreement.

| Dependency | License | Status |
|---|---|---|
| Signalsmith Stretch (`a670068`) | MIT | Vendored — Stretch node; carries one BAKE patch (D-016) |
| Signalsmith Linear (`146b26f`, `stft.h` + `fft.h`) | MIT | Vendored — FFT for Signalsmith Stretch |
| Apple frameworks (Accelerate, AVFAudio, Metal, AudioToolbox) | Apple SDK | Approved |
| Any GPL/LGPL/AGPL code | Copyleft | Banned |

## Why it matters

BAKE's own source is public under the GPL, but its signed builds are sold under the author's terms. Copyleft code from anyone else would bind those builds to the GPL; LGPL's relinking requirement is impractical inside a signed, sandboxed app bundle, so LGPL is banned too.

**Inspiration vs. code:** archived docs mention PaulXStretch-style stochastic blur and SwiftFlow-style canvases. Ideas and algorithms from papers are fine; **copying code** from a project requires checking its license first. Note PaulXStretch is GPL — reimplement from the published algorithm, don't port its source.

Third-party **Audio Unit plugins** loaded by users at runtime are not linked into BAKE and don't affect its license; they run out of process (see [DSP engine](DSP-engine-C#audio-unit-hosting)).

## Where it lives

Every dependency added to the Xcode project must be listed in a `THIRD_PARTY_NOTICES` file with its license; the app's About window shows required notices.

## Related

- PRD §3

## See also

[DSP engine](DSP-engine-C) (the vendored Signalsmith libraries), [BakeDSP](BakeDSP).
