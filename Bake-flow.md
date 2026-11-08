```mermaid
sequenceDiagram
    actor U as User
    participant W as ContentView
    participant S as BakeSession
    participant F as FileResolver
    participant C as GraphCompiler
    participant E as RenderEngine
    U->>W: Bake All (⌘B) or a card's Bake
    W->>S: bake(project)
    S->>S: state = baking(0), snapshot fingerprints
    S->>F: resolve files (collected copy, bookmark, path)
    F-->>S: asset URLs, folders, refreshed references
    S->>C: compile(project, asset info)
    alt compile fails
        C-->>S: CompileFailure
        S-->>W: failed(GraphIssues): red cards and pins
    else plan
        S->>E: render(request), off the main actor
        E-->>S: progress (to the status bar)
        E-->>S: files, summaries
        S-->>W: finished(outputs), cards show their last bake
    end
    S-->>W: refreshed file references, written back
```

## Steps

1. **Trigger.** Bake All (⌘B) bakes every Bake node; a card's Bake button bakes only that one (`keepingOnlyOutput`). Preview nodes are left out of a bake.
2. **Folders.** Each Bake node needs its own folder or the project's default. A missing one fails at once, on that card.
3. **Files** ([BakeSession](BakeSession)'s `FileResolver`). Each asset is found through its collected copy, then its bookmark (following moves), then its path. Moved files get fresh references.
4. **Compile** ([graph compiler](Graph-compiler)), with each source's length and channels.
5. **Render** ([render engine](Render-engine)), `@concurrent`, so the canvas stays responsive (NFR-1). Progress updates in 1% steps.
6. **Write.** WAVs at the chosen bit depth, each carrying the whole patch unless that's turned off in Settings. They're numbered versions unless set to overwrite, moved into place only if everything succeeded.
7. **Report.** Summaries land on every card that made something, with their [upstream fingerprints](Graph-compiler), so editing anything upstream later marks them out of date.

## Failure modes

- Compile errors: on their nodes and pins, including [inside custom nodes](Custom-node).
- Missing or unreadable source: the Audio card says so and offers Locate….
- Too big for a WAV, or for memory: refused before rendering.
- Write failure, or Cancel (⌘.): nothing is left in the folder.

Preview is the same flow for one Preview node, into the session's own folder, and then it plays.

Related: [BakeRender](BakeRender), [app](BAKE-app).
