`BakeCore/Sources/BakeGraph`, about 5,000 lines of Swift, no dependencies. Every other package imports it.

## Responsibilities

- **Model** (`Model/`): `ProjectFile`, `Node`, `Edge`, `AssetReference`, `CustomNodeDefinition`, `ParameterValue`, `NodeSummary`, `ProjectMigration`. See [document format](Document-format-bake).
- **Catalog** (`Catalog/`): `NodeKind` (50 user nodes plus the three custom-node kinds), `NodeCatalog` (every node's pins, parameters and [length rule](Length-rules)), `NodeCategory` (the Add Node submenus), titles, and per-node helpers (`LooperPlan`, `StepFXPattern`, `ClockDivision`, `SwitchSteps`, `BeatRepeatNotes`). `CustomNodeInterface.swift` gives a [custom node](Custom-node)'s pins and controls from its definition. The full list is the node catalog.
- **Editing** (`Editing/`): every edit the canvas makes, each keeping the graph valid. `GraphEditing` (add, move, remove, connect, parameters, modulation), `CustomNodeEditing` (group, ungroup, Make Feedback Group, ports, promotion, inside/storeInside), `AssetEditing` (assign, relink, collect, prune), `UpstreamFingerprints`.
- **Compiler** (`Compiler/`): the [graph compiler](Graph-compiler), from `CustomNodeFlattener` to `BufferPlanner`, plus `GraphIssues` (card messages), `FeedbackLoops` and `PreviewShapes`.
- **Formats**: `ProjectPackage` (the `.bake` package), `CustomNodeFile` (`.bakenode`), `BakedWorkflow` (the patch in a baked WAV).
- **Visuals** (`Visuals/`): plot math the card pictures draw, kept here so tests can check it against the kernels (`FrequencyResponse`, `TransferCurves`, `MorePlots`).

## Entry points

- `GraphCompiler.compile(_:assets:)`, `GraphCompiler.previewShapes`
- The `ProjectFile` editing extensions
- `ProjectPackage.project(from:)` and `fileWrapper(for:media:)`

## Tests

`BakeCore/Tests/BakeGraphTests`: compiler, editing, migration, package, catalog and plot tests. Rendering tests live in BakeRenderTests.

Used by: [BakeCanvas](BakeCanvas), [BakeRender](BakeRender), [BakeSession](BakeSession), [the app](BAKE-app). Flows: [bake](Bake-flow), [edit and undo](Edit-and-undo), [open and save](Open-and-save), [Group Selection](Group-Selection-to-a-custom-node).
