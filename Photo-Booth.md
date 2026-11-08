Takes a snapshot of its input at every trigger (a Clock, LFO, Logic…, or every 1/4 at its own BPM when nothing is wired). Each chunk becomes a pass of the batch.

**Add Node:** Batch  
**Inputs:** In (audio, required), Trigger (control)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Every | 1/1 · 1/2 · 1/4 · 1/8 · 1/16 · 1/32 · Ms | 1/4 |  |  |
| BPM | 20 to 300 | 120 |  |  |
| Every (ms) | 1 to 60 000 ms | 250 ms |  | when Every is Ms |
| Length | Until Next · Fixed | Until Next |  |  |
| Chunk Length | 1/1 · 1/2 · 1/4 · 1/8 · 1/16 · 1/32 · Ms | 1/16 |  | when Length is Fixed |
| Chunk Length (ms) | 1 to 60 000 ms | 100 ms |  | when Chunk Length is Ms |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Fade | 0 to 50 ms | 2 ms |  |  |
| Min Length | 0 to 1000 ms | 10 ms |  |  |

## Try

Audio (a groove) → Photo Booth → Batch Bake gives groove-001, groove-002 and so on.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
