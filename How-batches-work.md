**A batch bakes your patch once per file.** Each of those renders is a *pass*, and each pass is completely separate: pass 1 plays file 1 through the patch and writes its result, pass 2 starts fresh with file 2, and so on. Nothing carries over between passes: a reverb tail or a delay's feedback from file 1 never spills into file 2.

```mermaid
flowchart LR
    F["Folder: kick1, kick2, kick3"] --> P1["Pass 1: kick1 → Filters → Batch Bake → kick1.wav"]
    F --> P2["Pass 2: kick2 → Filters → Batch Bake → kick2.wav"]
    F --> P3["Pass 3: kick3 → Filters → Batch Bake → kick3.wav"]
```

The Batch nodes do one of four jobs in that picture.

## Sources: which file this pass plays

[Batch Audio](Batch-Audio) (a folder), [Large Audio Processor](Large-Audio-Processor) (slices of one long file) and [Photo Booth](Photo-Booth) (chunks cut at each trigger). In pass *n* the source plays its *n*th file. A plain Audio node in the same patch plays the same file in every pass.

## Batch Bake: one file per pass

[Batch Bake](Batch-Bake) writes what reaches it, once per pass. Names come from the source (`kick1.wav`), a number (`Kick_001`), or random words, so the files don't replace each other. A plain [Bake](Bake) is for one file; after a batch source the card asks you to use Batch Bake.

## Routers: where this pass goes

[For Each Splitter](For-Each-Splitter), [Merry-Go-Round](Merry-Go-Round) and [Spectral Sorter](Spectral-Sorter) have several outputs. In each pass, the pass goes down some of them; everything behind the others **sits that pass out**. So a Batch Bake behind an output writes only the files sent its way, and a folder split three ways becomes three folders that add up to it.

Outputs don't fill up or get overwritten. When a Merry-Go-Round with 8 outputs reaches file 9, it deals it to output 1 again, and output 1's Batch Bake simply writes its next file. Each Batch Bake numbers its own files, so give each branch its own folder.

(For moving one sound between outputs *while it plays*, at each bang, use [Switch](Switch). That works inside a single render.)

## Gathers: all the passes into one

[Concatenate](Concatenate), [Corpus Scatter](Corpus-Scatter) and [Ensemble Averager](Ensemble-Averager) work the other way round. In every pass they keep what reaches them; after the last pass they combine all of it into **one** sound (joined, scattered, or averaged). What comes after a gather runs **once**, on that result, so follow it with a plain Bake.

## Two that change the passes themselves

- [Combinatorial Matrix](Combinatorial-Matrix): the batches on its inputs A, B and C multiply, so there is one pass per combination (10 × 10 × 10 = 1 000).
- [Batch Conform](Batch-Conform) and Spectral Sorter look at each pass's sound first, then render it with what they found (a stretch, a route), so those passes render twice.

## Before you bake

Cards count ahead: "Bake 12 Files", "Joins 12 clips", "2 × 3 = 6 combinations", "8 chunks, every 1/4 at 120 BPM", or the first few deals of a Merry-Go-Round. The cards show the first file's sound (pass 1), so you can shape the chain on one file and then bake them all.

See also: [All nodes](All-nodes), decisions D-066 to D-076 in the Decision Log.
