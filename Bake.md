Writes what reaches it to a WAV file: 16-bit, 24-bit or 32-bit float, optionally with a wavetable chunk for Serum or Vital, and optional Clean Up (trim silence, fades, remove DC, normalize).

**Add Node:** In & Out  
**Inputs:** In (audio, required)  
**Outputs:** none

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| File Name | text | `bake` |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Bit Depth | 16-bit · 24-bit · 32-bit float | 24-bit |  |  |
| Wavetable Frames | Off · 256 · 512 · 1024 · 2048 · 4096 | Off |  |  |
| If the File Exists | Save a New Version · Replace It | Save a New Version |  |  |
| Clean Up | Off · On | Off |  |  |
| Noise Floor | -120 to -20 dB | -60 dB |  | when Clean Up is On |
| Micro-Fade | 0 to 50 ms | 2 ms |  | when Clean Up is On |
| Remove DC | Off · On | Off |  | when Clean Up is On |
| Normalize | Off · On | On |  | when Clean Up is On |
| Target Peak | -24 to 0 dB | -0.1 dB |  | when Clean Up is On |

## Try

Set Bit Depth to 32-bit float when the file is going back into BAKE or into a wavetable synth.

## See also

- [All nodes](All-nodes)
