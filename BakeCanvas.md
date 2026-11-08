`BakeCore/Sources/BakeCanvas`: about 4,500 lines of SwiftUI. It depends only on [BakeGraph](BakeGraph); it never renders or reads files.

## Contents

- `Model/CanvasModel.swift`: selection, drags, the pending wire, pages, parameter and trim previews, the keyboard and VoiceOver helpers. `Model/ProjectEditing.swift`: `Binding<ProjectFile>.edit`, one write per gesture. `Model/StressGraph.swift`: the 100-node benchmark patch.
- `Geometry/`: `Viewport` (pan and zoom), `NodeLayout` (pin anchors from constants), `WireCurve`, `CanvasHitTest`.
- `Views/WorkspaceView.swift`: the canvas, the Add Node menu, the inside-a-custom-node bar, `NodeActions` (what cards ask the app to do), and the keyboard handling.
- `Views/NodeCardView.swift`, `ParameterControls.swift` (pins, port rows, sliders, trim knob, file and folder rows, Page 1 and Page 2), `RenderedOutputView.swift` (last bake), `NodeVisualView.swift` and `MoreNodeVisuals.swift` (each node's picture), `ModulationLane.swift`, `LFOShapeView.swift`, `WaveformView.swift`.
- `Views/CanvasCommands.swift`: menu commands (zoom, Group, Ungroup, Make Feedback Group).
- `Views/Presentation.swift`: colours and value formatting.

Design: [canvas UI](Canvas-UI). Flows: [edit and undo](Edit-and-undo), [Group Selection](Group-Selection-to-a-custom-node).

## Tests

`BakeCore/Tests/BakeCanvasTests` (the model, geometry, drops, presentation) and the app's UI tests in `BAKE/BAKEUITests`.
