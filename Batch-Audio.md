Plays a folder of audio files, one file per pass of a batch. Everything after it runs once for each file.

**Add Node:** Batch  
**Inputs:** none  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Gain | -60 to 24 dB | 0 dB | ✓ |  |
| Files | All · WAV Only · Project Rate Only | All |  |  |
| Order | Name · Duration · File Size · Random | Name |  |  |
| Seed | 0 to 65 535 | 1 |  | when Order is Random |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Interpolation | Linear · Hermite · Sinc | Sinc |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

Batch Audio → Filters → Batch Bake processes a whole folder.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
