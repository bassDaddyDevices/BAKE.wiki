Generates single-cycle waveforms (Wavetable mode) or a playable oscillator, from shapes and harmonics with Warp and Morph.

**Add Node:** Wavetable  
**Inputs:** none  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | Wavetable · Oscillator | Wavetable |  |  |
| Shape | Sine · Triangle · Saw · Square · Pulse · Noise · Additive | Saw | ✓ |  |
| Frequency | 20 to 20 000 Hz | 110 Hz | ✓ | when Mode is Oscillator |
| Harmonic | 1 to 64 | 1 | ✓ | when Mode is Wavetable |
| Pulse Width | 0.01 to 0.99 | 0.5 | ✓ | when Shape is Pulse |
| Phase | 0 to 360 ° | 0 ° | ✓ |  |
| Warp | -1 to 1 | 0 | ✓ |  |
| Morph | 0 to 1 | 0 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Partials | text | `1 0.5 0.333 0.25` |  | when Shape is Additive |
| Frame Size | 256 · 512 · 1024 · 2048 · 4096 | 2048 |  | when Mode is Wavetable |
| Cycles | 1 to 256 | 1 |  | when Mode is Wavetable |
| Length | 0.01 to 600 s | 2 s |  | when Mode is Oscillator |
| Seed | 0 to 65 535 | 1 |  | when Shape is Noise |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

Single Cycle → effects → Wavetable Factory → Bake makes a wavetable for Serum or Vital.

## See also

- [All nodes](All-nodes)
