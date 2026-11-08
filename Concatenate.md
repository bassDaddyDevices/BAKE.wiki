Joins its inputs end to end (In 1, then In 2, …), with gaps or crossfades. In a batch it also joins every pass: each file's inputs in order, then the next file's. What comes after it runs once, on the joined result.

**Add Node:** Batch  
**Inputs:** In 1 (audio), In 2 (audio)  
**Outputs:** Out (audio)

## On the card

| Control | Range / options | Default | Modulatable | Shown |
|---|---|---|---|---|
| Gap | 0 to 10 000 ms | 0 ms |  |  |
| Crossfade | 0 to 1000 ms | 10 ms |  |  |
| Order | Input Index · Shortest First · Longest First · Random | Input Index |  |  |
| Seed | 0 to 65 535 | 1 |  | when Order is Random |

## Try

Three Audio nodes into In 1, In 2 and In 3 make one file; after a Batch Audio, wire the file into In 1 and a Reverse of it into In 2 for each sound then its reverse.

## See also

- [All nodes](All-nodes)
- [How batches work](How-batches-work)
