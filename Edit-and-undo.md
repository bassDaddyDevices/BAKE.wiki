SwiftUI records one undo step per write to a `FileDocument`. BAKE makes every gesture exactly one write.

```mermaid
sequenceDiagram
    actor U as User
    participant V as Card or canvas
    participant M as CanvasModel
    participant B as Binding.edit
    participant D as BakeDocument
    U->>V: drag a card, a slider or a wire
    V->>M: dragNode / preview / dragWire
    M-->>V: displayed(project): the drawn state
    U->>V: release
    V->>B: edit { model.endNodeDrag(in:) }
    B->>B: apply to a copy, compare
    B->>D: one write if anything changed
```

- **Preview, then commit.** While a gesture runs, `CanvasModel` holds it (`draggedNodes`, `parameterEdit`, `trimEdit`, `pendingWire`), and `displayed(_:)` draws the project with it applied. Nothing touches the document until release.
- **One write.** `Binding<ProjectFile>.edit` (`BakeCanvas/Model/ProjectEditing.swift`) applies the change to a copy and writes only if it differs. An edit that changes nothing makes no undo step.
- **Edits keep the graph valid.** The `ProjectFile` editing extensions in [BakeGraph](BakeGraph) check connections, clamp parameters, and keep repeated pins consistent.
- **Inside a custom node** the canvas edits the definition through a binding that reads `inside(_:)` and writes `storeInside(_:into:)`: still one write, so one undo step.
- **Larger edits are one write too.** Group Selection, Make Feedback Group and Collect Files each build the new document and write it once; undo puts everything back, including collected media.

Tests: `CanvasModelTests` (`writes == 1` per gesture), `ProjectEditingTests`, and the UI tests for undo and redo.

Related: [canvas UI](Canvas-UI), [BakeCanvas](BakeCanvas).
