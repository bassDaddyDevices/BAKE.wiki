Rebuilds the sound from its partials (sines plus noise): tilt, pitch, stretch, crystallize. With a second input: cross-synthesis, morph, splice or swap noise.

**Add Node:** Spectral  
**Inputs:** In (audio, required), B (audio), Freeze (control)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Partials | 16 to 16 384 | 128 |  |  |
| Tilt | -12 to 12 dB/oct | 0 dB/oct | ✓ |  |
| Sine / Noise | 0 to 1 | 0.5 | ✓ |  |
| Pitch | -24 to 24 st | 0 st | ✓ |  |
| Stretch | 0.25 to 8 × | 1 × |  |  |
| Crystallize | 0 to 1 | 0 | ✓ |  |
| Mode | Off · Cross · Morph · Splice · Swap Noise | Off |  |  |
| Amount | 0 to 1 | 1 | ✓ | when Mode is Cross or Morph or Splice or Swap Noise |
| Split | 100 to 10 000 Hz | 1000 Hz | ✓ | when Mode is Splice |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Frame Size | 1024 · 2048 · 4096 · 8192 · 16384 | 4096 |  |  |
| Tracking Hysteresis | 0 to 1 | 0.3 |  |  |
| Harmonics | All · Odd · Even | All |  |  |
| Quantize | 0 to 1 | 0 | ✓ |  |
| Scale | Chromatic · Major · Minor · Pentatonic | Chromatic |  |  |
| Root | C · C♯ · D · D♯ · E · F · F♯ · G · G♯ · A · A♯ · B | C |  |  |
| Glide | 0 to 500 ms | 50 ms | ✓ |  |
| Freeze Decay | 0 to 60 dB/s | 0 dB/s | ✓ |  |
| Phase Randomize | 0 to 1 | 0 | ✓ |  |
| Seed | 0 to 999 999 | 0 |  |  |
| Engine | Cpu · Gpu | Cpu |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
