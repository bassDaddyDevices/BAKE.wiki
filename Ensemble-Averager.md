Averages the spectra of every pass of a batch into one sound: 200 snares in, one composite snare out. Mean, Median or Geometric; lined up by Start, Onset or Peak.

**Add Node:** Batch  
**Inputs:** In (audio, required)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Averaging | Mean · Median · Geometric Mean | Mean |  |  |
| Variance Trim | 0 to 45 % | 0 % |  | when Averaging is Mean |
| Align | Start · Onset · Peak | Onset |  |  |
| Phase Accuracy | 0 to 100 % | 50 % |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| FFT Size | 512 · 1024 · 2048 · 4096 · 8192 · 16384 | 2048 |  |  |

## Try

For drums, Onset alignment with FFT Size 1024–2048. For very mixed folders, Median.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
