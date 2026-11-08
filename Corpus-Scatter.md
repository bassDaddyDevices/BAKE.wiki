Scatters every pass of a batch along one timeline (random, even or Euclidean timing), with pitch and pan variation. The same Seed gives the same result.

**Add Node:** Batch  
**Inputs:** In (audio, required)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Total Duration | 0.1 to 600 s | 10 s |  |  |
| Distribution | Poisson · Uniform · Euclidean | Poisson |  |  |
| Density | 0.1 to 200 /s | 8 /s |  | when Distribution is Poisson or Uniform |
| Timing Jitter | 0 to 100 % | 0 % |  | when Distribution is Uniform |
| Steps | 2 to 64 | 16 |  | when Distribution is Euclidean |
| Pulses | 1 to 64 | 5 |  | when Distribution is Euclidean |
| Step | 10 to 2000 ms | 125 ms |  | when Distribution is Euclidean |
| Pick | Random · In Order | Random |  |  |
| Pitch Jitter | 0 to 24 st | 0 st |  |  |
| Pan Spread | 0 to 100 % | 50 % |  |  |
| Level | -48 to 12 dB | -6 dB |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Grain Fade | 0 to 100 ms | 5 ms |  |  |
| Seed | 0 to 65 535 | 1 |  |  |

## Try

A folder of short hits with Density 20 makes a texture; Euclidean timing makes a groove.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
