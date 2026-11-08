Measures each clip (brightness, loudness, pitch or decay) and sends it to Low, Mid or High. With a Batch Bake on each output, a folder sorts itself into three.

**Add Node:** Batch  
**Inputs:** In (audio, required)  
**Outputs:** Low (audio), Mid (audio), High (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Measure | Centroid · Loudness · Pitch · Decay | Centroid |  |  |
| Low Cutoff | 20 to 20 000 Hz | 150 Hz |  | when Measure is Centroid |
| High Cutoff | 20 to 20 000 Hz | 3000 Hz |  | when Measure is Centroid |
| Low Cutoff | -90 to 0 dBFS | -30 dBFS |  | when Measure is Loudness |
| High Cutoff | -90 to 0 dBFS | -12 dBFS |  | when Measure is Loudness |
| Low Cutoff | 20 to 5000 Hz | 110 Hz |  | when Measure is Pitch |
| High Cutoff | 20 to 5000 Hz | 440 Hz |  | when Measure is Pitch |
| Low Cutoff | 1 to 20 000 ms | 100 ms |  | when Measure is Decay |
| High Cutoff | 1 to 20 000 ms | 500 ms |  | when Measure is Decay |
| If Unmeasured | Low · Mid · High · Drop | Drop |  |  |

## Try

A drum folder by Centroid separates kicks, snares and hats.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
