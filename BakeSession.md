`BakeCore/Sources/BakeSession`: about 700 lines, depending on [BakeGraph](BakeGraph) and [BakeRender](BakeRender).

## Contents

| File | Role |
|---|---|
| `BakeSession.swift` | `@Observable` main-actor state: `bake`, `preview`, `state` (idle, baking with progress, finished, failed with issues, cancelled, preview ready), card summaries and stale marks, source file info and waveforms, `missingAssets`, `collectedMedia`. Renders run `@concurrent`. |
| `FileAccess.swift` | Security-scoped bookmarks (`SecurityScopedFileAccess`, `PlainFileAccess` for tests) |
| `FileResolver.swift` | Where a project's files are right now: collected copy, bookmark, then path; refreshes references for moved files |
| `FileImport.swift` | Checks and bookmarks a picked audio file or folder |
| `MediaCache.swift` | Unpacks collected audio into Caches by content hash |
| `CustomNodeFiles.swift` | `CustomNodeLibrary`: the `.bakenode` library folder |
| `RenderIssues.swift` | Render errors as card messages |
| `PreviewPlayer.swift`, `AudioOutputDevices.swift` | Preview playback and the output device |
| `AppPreferences.swift` | Settings keys |

Flows: [bake](Bake-flow), [open and save](Open-and-save).

## Tests

`BakeCore/Tests/BakeSessionTests`: bakes end to end, file access and moved files, relink, Collect Files, the library, preferences, and the NFR-1 main-thread check.
