# BAKE wiki

BAKE is a native macOS **Resampling Audio Workstation** for Apple Silicon. You patch audio through a node graph on a SwiftUI canvas, then *bake* the result to a file offline; nothing runs in real time. 75 nodes ship today, across effects, dynamics, time and space, spectral processing, wavetables, routing, modulation and batch processing, plus custom nodes.

**Start here:** [All nodes](All-nodes) has a page for every node, and [How batches work](How-batches-work) explains baking whole folders. The rest of this wiki describes how BAKE is built. Pages name source files as code spans such as `BakeCore/Sources/BakeGraph/Compiler/GraphCompiler.swift`.

## Architecture at a glance

```mermaid
flowchart LR
    User((User)) --> Canvas[BakeCanvas<br/>SwiftUI canvas]
    Canvas --> Doc[(.bake package<br/>project.json + Media)]
    Canvas --> Graph[BakeGraph<br/>model, editing]
    Graph --> Compiler[Graph compiler]
    Compiler --> Plan[RenderPlan]
    Session[BakeSession] --> Compiler
    Session --> Engine[BakeRender<br/>render engine]
    Plan --> Engine
    Engine --> CPP[BakeDSP<br/>C++20 kernels]
    Engine --> Metal[BakeGPU<br/>Metal kernels]
    CPP <--> Pool[(Shared MTLBuffer pool)]
    Metal <--> Pool
    Engine --> Files[(WAV files<br/>with the patch inside)]
```

## Map

**Architecture**
- [Architecture overview](Architecture-overview): layers, packages, dependency rules, threading
- [Graph compiler](Graph-compiler): flattening, scheduling, lengths, feedback loops, buffer planning
- [Render engine](Render-engine): the buffer pool, processors, chunks, all-or-nothing output
- [DSP engine (C++)](DSP-engine-C): kernel conventions and shared machinery
- [GPU engine (Metal)](GPU-engine-Metal): the GPU nodes and CPU parity
- [Canvas UI](Canvas-UI): cards, wiring, custom nodes, keyboard and VoiceOver
- [Document format](Document-format-bake): the `.bake` package, schemas, collected media, `.bakenode`

**Modules**
- [BakeGraph](BakeGraph), [BakeDSP](BakeDSP), [BakeGPU](BakeGPU), [BakeRender](BakeRender), [BakeCanvas](BakeCanvas), [BakeSession](BakeSession), [the BAKE app](BAKE-app)
- [All nodes](All-nodes): one page per node, in plain words, with every control (generated from the code)
- Node catalog: every node, its pins, controls and status

**Flows**
- [Bake](Bake-flow): the Bake button to files and card pictures
- [Edit and undo](Edit-and-undo): one gesture, one write, one undo step
- [Open and save](Open-and-save): schema checks, migration, collected media
- [Group Selection to a custom node](Group-Selection-to-a-custom-node)

**Concepts**
- [Resampling Audio Workstation](Resampling-Audio-Workstation-RAW), [Dual-surface node](Dual-surface-node), [Modulation signal](Modulation-signal), [Bang convention](Bang-trigger-convention)
- [Length rules](Length-rules), [Chunk invariance](Chunk-invariance), [Saved sound never changes](Saved-sound-never-changes), [Zero-copy buffer](Zero-copy-buffer)
- [Custom node](Custom-node), [Feedback loop](Feedback-loop), [Licensing policy](Licensing-policy)

**Guides**
- Node development spec: the contract for adding nodes and fixing bugs
- Open node specs: agreed specs, including custom nodes (§12)
- Requirements coverage: every PRD requirement against its tests (M6)

**History**: wiki log. **Archive**: superseded originals, image-engine PRD, architecture blueprint, integration strategy.
