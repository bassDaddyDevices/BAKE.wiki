`BakeCore/Sources/BakeCanvas` is the node editor. `WorkspaceView` is the canvas, `NodeCardView` a card, and `CanvasModel` the in-progress interaction state. The document stays the source of truth: gestures preview in `CanvasModel` and reach the document in one write when they end ([edit and undo](Edit-and-undo)).

```mermaid
flowchart TD
    W[WorkspaceView] --> G[DotGrid + FeedbackGroupLayer + WireLayer]
    W --> C[NodeCardView per node]
    C --> H[Header: title, P1/P2 flip]
    C --> R[PortRows: PinDot + labels]
    C --> P1[MacroPage: picture, controls, last bake]
    C --> P2[ModulationPage: ticks, settings, promote]
    W --> M[CanvasModel: selection, drags, wire, pages]
```

## Cards

- Every card is a [dual-surface node](Dual-surface-node): Page 1 has the picture and macro controls, Page 2 the modulation ticks and settings. Ticking spawns a [modulation](Modulation-signal) pin with a trim knob.
- Pin anchors come from `NodeLayout` constants, not SwiftUI layout, so wires stay attached during drags.
- Pictures: `NodeVisualView` and `MoreNodeVisuals` draw each node's behaviour, mostly from plot functions in `BakeGraph/Visuals` that tests check against the kernels. `RenderedOutputView` shows the last bake (waveform and a cached spectrogram).
- Issues from the [compiler](Graph-compiler) mark cards and pins red. Audio cards show missing files with **Locate…**.
- Cards are `Equatable`, so panning doesn't redraw their contents.

## Wiring

Drag from a pin; candidates are worked out once when the drag starts. Without dragging, activating two pins wires them (`CanvasModel.activatePin`, for VoiceOver).

## Custom nodes

Group Selection (⌘G), Ungroup (⇧⌘G) and Make Feedback Group (⌥⌘G) come from `CanvasCommands`. Double-clicking a custom node opens it: the canvas switches to its definition (`ProjectFile.inside`), and edits write back with `storeInside`. Inputs and Outputs cards hold its ports (rename, reorder, add with `+`); Page 2 toggles promote controls to the outer card. See [custom node](Custom-node) and the [Group Selection flow](Group-Selection-to-a-custom-node).

## Keyboard and accessibility

- Tab and Shift-Tab select cards, the arrow keys nudge, Space flips, and Delete removes. They act only while the canvas has focus, so text fields keep their keys.
- VoiceOver: pins have labels, values and actions; cards announce selection and offer actions; the wire layer and dot grid are hidden. Audited in M6 step 5.

Related: [BakeCanvas module](BakeCanvas).
