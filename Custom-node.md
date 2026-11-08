A **custom node** is a reusable group of cards shown as one card. Its **definition** (`CustomNodeDefinition`) lives in the document (`ProjectFile.customNodes`); each **instance** is a node of kind `custom` that points at it, so editing the inside changes every instance.

- **Interface.** One Inputs card and one Outputs card inside hold the ports (`CustomPort`: a stable ID plus a name). The IDs are the instance's pin IDs, so rename and reorder never break a wire. Macros inside, and parameters promoted on Page 2, become the instance's controls (`macro.N`, `p.<node>.<param>`).
- **What can't be inside:** Audio, Bake or Preview (the patch's own in and out), or another custom node. A [feedback loop](Feedback-loop) can be, if it's wholly inside.
- **Compiling.** `CustomNodeFlattener` expands every instance into ordinary nodes first, so the engine never sees one and it costs nothing at bake time. Errors show on the outer card and the inner one.
- **Sharing.** `.bakenode` files and the library ([document format](Document-format-bake)).

Related: [Group Selection flow](Group-Selection-to-a-custom-node), [graph compiler](Graph-compiler), [canvas UI](Canvas-UI), spec §12 in open node specs.
