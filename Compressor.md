Compressor, expander or gate, with a sidechain input, peak or RMS detection, stereo or mid/side linking and sidechain filters.

**Add Node:** Effects › Dynamics  
**Inputs:** In (audio, required), Sidechain (audio)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Threshold | -80 to 0 dB | -18 dB | ✓ |  |
| Ratio | 1 to 100 | 4 | ✓ |  |
| Makeup | -24 to 48 dB | 0 dB | ✓ |  |
| Mix | 0 to 1 | 1 | ✓ |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Mode | Compressor · Expander · Gate | Compressor |  |  |
| Detector | Peak · RMS | RMS |  |  |
| RMS Window | 1 to 200 ms | 20 ms |  | when Detector is RMS |
| Knee | 0 to 24 dB | 6 dB |  |  |
| Attack | 0 to 500 ms | 5 ms |  |  |
| Release | 1 to 5000 ms | 120 ms |  |  |
| Hold | 0 to 2000 ms | 0 ms |  |  |
| Hysteresis | 0 to 24 dB | 3 dB |  | when Mode is Expander or Gate |
| Range | 0 to 120 dB | 60 dB |  | when Mode is Expander or Gate |
| Link | 0 to 1 | 1 |  |  |
| Stereo | Left / Right · Mid / Side | Left / Right |  |  |
| SC High-pass | 0 to 2000 Hz | 0 Hz |  |  |
| SC Low-pass | 0 to 20 000 Hz | 0 Hz |  |  |
| Auto Makeup | Off · On | Off |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## See also

- [All nodes](All-nodes)
