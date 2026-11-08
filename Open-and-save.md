```mermaid
sequenceDiagram
    participant OS as macOS
    participant D as BakeDocument
    participant P as ProjectPackage
    participant M as ProjectMigration
    participant W as ContentView
    participant C as MediaCache
    participant S as BakeSession
    OS->>D: open song.bake
    D->>P: project(from:)
    P->>P: probe schemaVersion, refuse if newer than 7
    P->>M: migrate with frozen defaults for older schemas
    D->>P: media(from:) the Media folder
    W->>C: unpack(media), off the main actor
    C-->>S: collectedMedia URLs
    W->>S: refreshAssetInfo: lengths, waveforms, missing files
    Note over W,S: Saving: fileWrapper(project, media), with only the media some asset uses
```

- **Schema.** `ProjectPackage` reads `schemaVersion` first, so a document from a newer BAKE fails clearly rather than half-loading.
- **Migration.** [Saved sound never changes](Saved-sound-never-changes): each frozen default writes the old value of a parameter for documents saved before it changed.
- **Collected media.** Read with the package and unpacked once into Caches by content hash ([document format](Document-format-bake)). Collected assets play from there wherever the package went.
- **Moved files.** Not collected: found through their bookmark, and references refreshed after the next bake. Not found: the Audio card shows Missing and Locate….
- **Saving** writes `project.json`, plus `Media/` holding only the media some asset still uses.
- **Other ways in.** A baked WAV dropped on the canvas opens its embedded patch as a new document; a `.bakenode` dropped on it adds a custom node.

Related: [BakeGraph](BakeGraph), [BakeSession](BakeSession), [app](BAKE-app).
