Builds a wavetable from the cycles fed into it; Bake writes it in a form Serum and Vital read.

**Add Node:** Wavetable  
**Inputs:** In 1 (audio), In 2 (audio)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Morph | Linear · Spectral · Fragments | Linear |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Frame Size | 256 · 512 · 1024 · 2048 · 4096 | 2048 |  |  |
| Source | First1024 · Whole | Whole |  |  |
| Frames | 2 to 256 | 64 |  |  |
| Zero Snap | Off · On | On |  |  |
| DC Removal | Off · On | On |  |  |
| Phases | Keep · Align · Minimum Crest · Random | Keep |  |  |
| Normalize | Off · Per Frame · Table | Per Frame |  |  |
| Fragments | 4 · 8 · 16 · 32 | 8 |  | when Morph is Fragments |
| Seed | 0 to 65 535 | 1 |  |  |

## Try

Set the Bake to 32-bit float.

## See also

- [All nodes](All-nodes)
