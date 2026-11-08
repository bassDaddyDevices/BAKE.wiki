Deals each file of a batch to one output in turn: Forward, Ping-Pong, Random or a typed Pattern, Hold files at a time.

**Add Node:** Batch  
**Inputs:** In (audio, required)  
**Outputs:** Out 1 (audio), Out 2 (audio), Out 3 (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Outputs | 2 · 3 · 4 · 5 · 6 · 7 · 8 | 3 |  |  |
| Order | Forward · Ping-pong · Random · Pattern | Forward |  |  |
| Pattern | text | `1 2 3` |  | when Order is Pattern |
| Hold | 1 to 64 | 1 |  |  |

## Settings (Page 2)

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Seed | 0 to 65 535 | 1 |  | when Order is Random |

## Try

After a Large Audio Processor, Hold 4 keeps runs of consecutive slices together.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
