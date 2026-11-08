```mermaid
flowchart TD
    Sel[Select cards] -->|⌘G| Can{canGroup?}
    Can -->|no: Audio, Bake, Preview, a custom node, or a feedback loop cut in two| Off[Menu disabled]
    Can -->|yes| G[groupNodes]
    G --> D[New CustomNodeDefinition: the cards, an Inputs card, an Outputs card]
    G --> I[Instance node in their place, wired to the same sources and consumers]
    I -->|double-click| In[Edit inside: inside / storeInside]
    I -->|bake| Fl[CustomNodeFlattener expands it]
    Fl --> Same[Renders bit-identically to the original cards]
```

1. **Can it group?** `ProjectFile.canGroup`: not the patch's own in or out (Audio, Bake, Preview), not a custom node or its boundary, and every [feedback loop](Feedback-loop) wholly inside or wholly outside.
2. **Group** (`groupNodes`, `BakeGraph/Editing/CustomNodeEditing.swift`). One input port per outside source and one output port per inside source, named after what they reach and ordered like the cards outside, so wires stay straight. Macros inside become the custom node's controls.
3. **Edit inside.** The definition is shared by every instance, so a change applies everywhere. Ports can be renamed, reordered and added (`+`), and inner controls promoted.
4. **Compile.** The [compiler](Graph-compiler) flattens each instance with derived IDs and maps errors back to the outer card and to the inner card at fault.
5. **Ungroup** puts the cards back. **Make Feedback Group** groups a chain and wraps it in a Feedback node's loop.
6. **Share.** Save to Library, or Export as a [`.bakenode`](Document-format-bake).

Tests: `CustomNodeTests`, `CustomNodeEditingTests`, `FeedbackGroupTests`, `InsideIssuesTests`, `CustomNodeFileTests`.

Related: [custom node](Custom-node), [canvas UI](Canvas-UI).
