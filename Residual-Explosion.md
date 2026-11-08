Simplifies the sound (fewer bits, or quiet samples removed) and turns up what was thrown away; Body blends the original back in. Runs on the GPU.

**Add Node:** Effects › Distortion  
**Inputs:** In (audio, required)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | Collapse · Sparsify | Collapse | ✓ |  |
| Severity | 0 to 1 | 0.5 | ✓ |  |
| Residual Gain | 0 to 60 dB | 18 dB | ✓ |  |
| Body | 0 to 1 | 1 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mix | 0 to 1 | 1 | ✓ |  |
| Oversampling | 1× · 2× · 4× · 8× · 16× · 32× · 64× · 128× · 256× | 8× |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
