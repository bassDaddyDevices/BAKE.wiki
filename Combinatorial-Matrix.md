Layers inputs A, B and C. In a batch, every combination of the files on A, B and C becomes its own pass: 10 × 10 × 10 = 1 000 files.

**Add Node:** Batch  
**Inputs:** A (audio), B (audio), C (audio)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Level A | -48 to 12 dB | 0 dB | ✓ |  |
| Level B | -48 to 12 dB | 0 dB | ✓ |  |
| Level C | -48 to 12 dB | 0 dB | ✓ |  |
| Alignment | Start · Peak · Random | Peak |  |  |
| Ceiling | -24 to 0 dBFS | -0.3 dBFS |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Align Range | 1 to 500 ms | 50 ms |  | when Alignment is Peak or Random |
| Seed | 0 to 65 535 | 1 |  | when Alignment is Random |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

Clicks on A and subs on B → Batch Bake gives click03+sub07.wav and so on.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
