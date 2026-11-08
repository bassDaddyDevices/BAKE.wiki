Lo-fi degradation: bit reduction, downsampling, sample-and-hold and bitwise modes.

**Add Node:** Effects › Distortion  
**Inputs:** In (audio, required)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | Classic · Bit Reduction · Downsampling · Sample & Hold · Bitwise | Classic | ✓ |  |
| Bit Depth | 1 to 32 | 8 | ✓ | when Mode is Bit Reduction or Bitwise or Classic |
| Rate Divider | 1 to 256 × | 1 × | ✓ | when Mode is Classic or Downsampling or Sample & Hold |
| Mix | 0 to 1 | 1 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Bit Steps | Whole · Fractional | Fractional |  | when Mode is Bit Reduction or Classic |
| Interpolation | Sample & Hold · Linear | Sample & Hold |  | when Mode is Classic or Downsampling |
| Dither | Off · Triangular · Shaped | Off |  | when Mode is Bit Reduction or Classic |
| Anti-alias | Biquad · Linear Phase | Linear Phase |  | when Mode is Downsampling |
| Operator | AND · OR · XOR | XOR | ✓ | when Mode is Bitwise |
| Mask | 0 to 65 535 | 21 845 | ✓ | when Mode is Bitwise |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
