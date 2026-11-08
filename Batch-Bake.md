Writes one file per pass of a batch, named after the source, numbered (Kick_001), or with random words. Clean Up is optional.

**Add Node:** Batch  
**Inputs:** In (audio, required)  
**Outputs:** none

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Naming | Source · Numbered · Random | Source |  |  |
| File Name | text | `{source}` |  | when Naming is Numbered or Source |
| Digits | 1 · 2 · 3 | 3 |  | when Naming is Numbered |
| Seed | 0 to 65 535 | 1 |  | when Naming is Random |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Bit Depth | 16-bit · 24-bit · 32-bit float | 24-bit |  |  |
| If the File Exists | Save a New Version · Replace It · Skip It | Save a New Version |  |  |
| Clean Up | Off · On | Off |  |  |
| Noise Floor | -120 to -20 dB | -60 dB |  | when Clean Up is On |
| Micro-Fade | 0 to 50 ms | 2 ms |  | when Clean Up is On |
| Remove DC | Off · On | Off |  | when Clean Up is On |
| Normalize | Off · On | On |  | when Clean Up is On |
| Target Peak | -24 to 0 dB | -0.1 dB |  | when Clean Up is On |

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
