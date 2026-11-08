Wires can't form cycles, except through a **Feedback** node's `return` pin. The Feedback node's Out feeds a chain; the chain's end wires back into Return, heard `delay` later, damped and saturated, and added to the input.

- **Detecting it** (`BakeGraph/Compiler/FeedbackLoops.swift`). A return wire whose source is downstream of its Feedback node is a back-edge. The loop's members are every node between Out and that source.
- **Scheduling.** Back-edges are left out of the ordering, and a loop's steps are made contiguous ([graph compiler](Graph-compiler)).
- **Rendering.** The [engine](Render-engine) runs a loop's steps in lockstep blocks no longer than the delay, so Return only ever reads audio that's already written.
- **Rules.** Every member must be causal (`NodeCatalog.isCausal`: no lookahead, no whole-input analysis), so linear-phase Filters and oversampled shapers can't be inside. Every member must be as long as the Feedback node. A Feedback node can't be inside another loop.
- **Make Feedback Group** wraps a chain in a loop inside a [custom node](Custom-node); grouping never cuts a loop in two.

Tests: `FeedbackCompilerTests`, `FeedbackEngineTests`, `FeedbackCausalityTests`, `FeedbackGroupTests`.
