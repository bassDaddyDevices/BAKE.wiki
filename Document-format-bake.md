A `.bake` document is a package (a folder), read and written by `ProjectPackage` in `BakeCore/Sources/BakeGraph/ProjectPackage.swift` and wrapped by `BakeDocument` in the app.

```
song.bake/
  project.json     ProjectFile: settings, nodes, edges, assets, customNodes
  Media/           collected audio (Collect Files), only files some asset uses
```

## project.json

`ProjectFile` (`Model/ProjectFile.swift`) is pretty-printed, sorted-keys JSON, so documents diff cleanly. It holds the settings, nodes (with positions, parameters, Page 2 ticks and trims), edges, asset references, and the definitions of every custom node it uses (`customNodes`), so a document opens anywhere.

## Schema and migration

- `ProjectFile.currentSchemaVersion` is **10**. A newer schema is refused when opening, with a clear error, rather than half-loaded.
- `ProjectMigration` (`Model/ProjectMigration.swift`) brings older documents up to date without changing their sound: **frozen defaults** write the old value of a parameter whose default changed. See [saved sound never changes](Saved-sound-never-changes).

| Schema | What it added |
|---|---|
| 2–4 | Distortion, Resonator, Waveshaper, Wavefolder and Envelope changes, each with frozen defaults |
| 5 | Custom nodes in the document |
| 6 | Looper Repeat mode and repeating Envelopes (old ones frozen to Once) |
| 7 | Collected media (`AssetReference.packagePath`) |
| 8 | Wavetable Factory Source and Redux Bit Steps / Anti-alias (saved nodes keep the first 1,024 frames, whole bits and the biquad) |
| 9 | Wider Granular Cloud, Stutter and Flanger ranges (saved nodes keep `modulationRange: legacy`); the through-zero Flanger (saved ones stay causal) |
| 10 | Switch became many-in, one-out (saved Switches become `stepSwitchFanOut`, with the same pins and sound) |

## Files

- `AssetReference`: `lastKnownPath`, a security-scoped `bookmark`, and, once collected, `packagePath`. Under the app sandbox, `BakeSession`'s `FileResolver` tries the collected copy, then the bookmark (which follows moves), then the path.
- **Locate…** points a reference at a new place, for every node using it. **Collect Files** copies the audio into `Media/` (`MediaCache` unpacks it once into Caches for the engine). See the [open and save flow](Open-and-save).

## Other formats

- **`.bakenode`** (`CustomNodeFile.swift`): one custom node definition and the audio it plays, for the library or for sharing. It has its own format version and is migrated like a document.
- **The patch inside a baked WAV** (`BakedWorkflow.swift`): every Bake node writes the whole patch into a `bake` RIFF chunk, so dropping the WAV on the canvas reopens it.
- A WAV can't pass 4 GB; the [compiler](Graph-compiler) refuses bakes that would.

Related: [BakeGraph module](BakeGraph), [BakeSession module](BakeSession), [app module](BAKE-app).
