Stretches and repitches every file to a Target BPM and Key. It reads the tempo and key from the file name when it can (128bpm, Am), otherwise it detects them.

**Add Node:** Batch  
**Inputs:** In (audio, required)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Conform | Tempo Key · Tempo · Key | Tempo Key |  |  |
| Target BPM | 40 to 300 | 120 |  | when Conform is Tempo or Tempo Key |
| Target Key | C · C# · D · D# · E · F · F# · G · G# · A · A# · B | C |  | when Conform is Key or Tempo Key |
| Stretch Depth | 0 to 100 % | 100 % |  | when Conform is Tempo or Tempo Key |
| Key Offset | -24 to 24 st | 0 st | ✓ |  |
| Formants | Preserve · Shift | Shift |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| FFT Size | 1024 · 2048 · 4096 · 8192 | 4096 |  |  |

Controls marked ✓ can be modulated: tick them on Page 2 and a pin appears for each.

## Try

Formants on Preserve for vocals and solo instruments; Shift for everything else.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
