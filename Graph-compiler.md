`GraphCompiler.compile(_:assets:)` in `BakeCore/Sources/BakeGraph/Compiler/GraphCompiler.swift` turns an editable project into an immutable `RenderPlan`. Stages run in order and stop at the first that finds problems, reporting all of that stage's errors.

```mermaid
flowchart LR
    P[ProjectFile] --> F[Flatten custom nodes]
    F --> V[Validate structure]
    V --> S[Schedule]
    S --> L[Resolve lengths]
    L --> FL[Feedback loop lengths]
    FL --> W[WAV size check]
    W --> B[Plan buffers]
    B --> R[RenderPlan]
```

## Stages

1. **Flatten** (`CustomNodeFlattener.swift`). Every [custom node](Custom-node) is expanded into the nodes of its definition, with IDs derived from SHA-256(instance ‖ inner), so plans are identical on every compile. Ports, Macros and promoted controls are rewired; the boundary cards disappear. The rest of the compiler never sees a custom node.
2. **Validate** (`StructureValidator.swift`). Unknown nodes and pins, wrong directions, type mismatches (control may not feed audio), several wires into one input, invalid parameters and modulation.
3. **Schedule** (`Scheduler.swift`). Walks upstream from every Bake and Preview node (anything not reached is skipped), then orders with Kahn's algorithm. Ties go to the earliest-created node, so wire order never changes a plan. Wires that close a [feedback loop](Feedback-loop) are left out of the ordering; each loop's steps are made contiguous.
4. **Lengths** (`SignalResolver.swift`). Each node's frames and channels from its [length rule](Length-rules): `asset`, `sameAsInput`, `scaledInput`, `followsConsumers`, `longestInput`, `looped`, `extendedInput`, `generated`, `seconds`, `byChoice`.
5. **Feedback lengths.** Every node in a loop must be as long as its Feedback node (`feedbackLengthMismatch`); lookahead nodes can't be in one (`feedbackNotCausal`, from `NodeCatalog.isCausal`).
6. **WAV size.** A Bake or Preview whose file would pass 4 GB is refused before rendering (`CompileError.outputTooLarge`, `WAVLimit`).
7. **Buffers** (`BufferPlanner.swift`). Every output pin gets a pooled slot, best-fit, recycled after its last reader. Loops get a `RenderLoop` with a block size no longer than their delay.

## Errors land on cards

Errors from flattened nodes are mapped back to the custom node the user sees (`CompileError.mappingNodes`), and kept a second time on the definition's own cards (`CompileFailure.inside`). `GraphIssues` (`GraphIssues.swift`) turns them into short messages on nodes and pins, which the [canvas](Canvas-UI) shows, including inside a custom node.

## Other entry points

- `GraphCompiler.previewShapes`: every node's length for the cards, before a bake.
- `ProjectFile.upstreamFingerprints()` (`Editing/UpstreamFingerprints.swift`): marks a card's last bake out of date when anything feeding it changes.

## Design decisions

- Determinism is a hard rule (NFR-2): stable IDs, creation-order ties, no hash-order iteration.
- Plans are values (`Sendable`), so a bake works on a snapshot while editing continues.
- See [chunk invariance](Chunk-invariance) and [saved sound never changes](Saved-sound-never-changes) for the rules the plan is held to.

Related: [BakeGraph module](BakeGraph), [Bake flow](Bake-flow), [Group Selection flow](Group-Selection-to-a-custom-node).
