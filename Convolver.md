Puts a sound in the space (or texture) of another: wire an impulse response into IR, or leave IR empty to convolve the sound with itself.

**Add Node:** Time  
**Inputs:** In (audio, required), IR (audio)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mix | 0 to 1 | 1 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Normalize IR | On · Off | On |  |  |
| Trim IR | 0 to 600 s | 0 s |  |  |
| Pre-delay | 0 to 2000 ms | 0 ms |  |  |
| Stretch IR | 0.25 to 4 | 1 |  |  |
| Reverse IR | Off · On | Off |  |  |
| Stereo | Matrix · True Stereo | Matrix |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

Audio → Convolver ← Batch Audio (on IR) → Batch Bake convolves one sound with every file in a folder.

## See also

- [All nodes](All-nodes)
