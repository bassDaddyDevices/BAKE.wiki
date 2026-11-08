Cuts one long recording into slices (at transients, by musical length, or every few seconds) and plays one slice per pass.

**Add Node:** Batch  
**Inputs:** none  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Gain | -60 to 24 dB | 0 dB | ✓ |  |
| Slice Mode | Transient · Musical Time · Seconds | Transient |  |  |
| Threshold | -80 to 0 dB | -40 dB |  | when Slice Mode is Transient |
| Sensitivity | 1 to 24 dB | 6 dB |  | when Slice Mode is Transient |
| BPM | 20 to 300 | 120 |  | when Slice Mode is Musical Time |
| Length | 1/4 Bar · 1/2 Bar · 1 Bar · 2 Bars · 4 Bars · 8 Bars | 1 Bar |  | when Slice Mode is Musical Time |
| Every | 0.05 to 600 s | 2 s |  | when Slice Mode is Seconds |
| Min Length | 10 to 10 000 ms | 100 ms |  |  |
| Max Length | 0.1 to 600 s | 10 s |  |  |
| Micro-Fade | 0 to 5 ms | 2 ms |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Back-track | On · Off | On |  | when Slice Mode is Transient |
| Length Jitter | 0 to 100 % | 0 % |  |  |
| Seed | 0 to 65 535 | 1 |  |  |
| Interpolation | Linear · Hermite · Sinc | Sinc |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

A long jam → Large Audio Processor → Batch Bake gives a folder of one-shots.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
