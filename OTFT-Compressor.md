Over-the-top spectral compression: every frequency bin gets its own upward and downward compressor, for extreme flattening and detail.

**Add Node:** Spectral  
**Inputs:** In (audio, required), Sidechain (audio)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Down Threshold | -80 to 0 dB | -24 dB | ✓ |  |
| Down Ratio | 1 to 100 | 4 | ✓ |  |
| Up Threshold | -90 to -10 dB | -60 dB | ✓ |  |
| Up Ratio | 1 to 20 | 2 | ✓ |  |
| Max Boost | 0 to 48 dB | 12 dB | ✓ |  |
| Attack | 0.1 to 500 ms | 10 ms | ✓ |  |
| Release | 1 to 5000 ms | 120 ms | ✓ |  |
| Mix | 0 to 1 | 1 | ✓ |  |
| Output Gain | -24 to 24 dB | 0 dB | ✓ |  |
| Threshold Curve | text | (empty) |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| FFT Size | 2048 · 4096 · 8192 · 16384 · 32768 · 65536 | 8192 |  |  |
| Overlap | 75 · 87.5 | 75 |  |  |
| Bands | All · 1024 · 512 · 256 · 128 · 64 · 32 · 16 · 8 | All |  |  |
| Time Tilt | 0 to 1 | 0 |  |  |
| Smooth Freq | 0 to 1 | 0.3 |  |  |
| Smooth Time | 0 to 1 | 0.3 |  |  |
| Knee | 0 to 24 dB | 6 dB |  |  |
| Detector | Causal · Anticipating | Causal |  |  |
| Stereo Link | Independent · Linked · Mid / Side | Linked |  |  |
| Auto Makeup | Off · On | Off |  |  |
| Engine | Cpu · Gpu | Cpu |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
