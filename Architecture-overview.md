BAKE is a SwiftUI app over one Swift package, **BakeCore**, with six targets. The app target (`BAKE/BAKE/`) is thin: documents, the window, and settings. Everything else lives in the package, so it builds and tests with `swift test` and no app.

```mermaid
flowchart TD
    App[BAKE app<br/>documents, window, settings] --> Canvas[BakeCanvas<br/>SwiftUI node editor]
    App --> Session[BakeSession<br/>bakes, files, library]
    Canvas --> Graph[BakeGraph<br/>model, catalog, compiler, editing]
    Session --> Graph
    Session --> Render[BakeRender<br/>render engine, processors]
    Render --> Graph
    Render --> DSP[BakeDSP<br/>C++20 kernels]
    Render --> GPU[BakeGPU<br/>Metal kernels]
```

## Layers

| Layer | Packages | Role |
|---|---|---|
| Control plane (Swift) | [BakeGraph](BakeGraph), [BakeCanvas](BakeCanvas), [BakeSession](BakeSession), [app](BAKE-app) | The document model, editing, compiling a patch into a plan, and the UI. Pure Swift; BakeGraph has no C++ and no Metal. |
| Engine (Swift) | [BakeRender](BakeRender) | Runs a plan: one processor per step, chunk by chunk, over a shared buffer pool. |
| CPU DSP (C++20) | [BakeDSP](BakeDSP) | Time-domain and spectral kernels in `bake::dsp`, called through Swift C++ interop. |
| GPU DSP (Metal) | [BakeGPU](BakeGPU) | Compute kernels for the massively parallel nodes (Resonator, Residual Explosion, Fractal Filter, GPU oversampling). |

The [Metal engine is a peer of the CPU engine](GPU-engine-Metal), not a fallback: both read and write the same unified-memory buffers ([zero-copy buffer](Zero-copy-buffer)).

## Dependency rules

From `BakeCore/Package.swift`:

- `BakeGraph` depends on nothing. Anything that needs the model imports it.
- `BakeCanvas` depends only on `BakeGraph`: the canvas never renders or reads files. File pickers belong to the app window (`NodeActions` closures), and the library and media cache come in as data.
- `BakeRender` depends on `BakeGraph`, `BakeDSP` and `BakeGPU`, with C++ interop on.
- `BakeSession` depends on `BakeGraph` and `BakeRender`.

## Threading

- The UI and the document are on the main actor. Every edit is one write to the document binding, so one [undo step](Edit-and-undo).
- A bake runs off the main actor (`@concurrent` in `BakeSession`), and progress hops back in small steps. NFR-1 is measured by `MainThreadDuringBakeTests`: the main actor is never held for a frame.
- Inside a render, steps run in order. GPU steps `await` their command buffers ([render engine](Render-engine)).

## The big pieces

- [Graph compiler](Graph-compiler): a project to a [render plan](Render-engine).
- [Render engine](Render-engine): a plan to files and summaries.
- [DSP engine](DSP-engine-C) and [GPU engine](GPU-engine-Metal): the kernels.
- [Canvas UI](Canvas-UI): cards, wires, custom nodes, accessibility.
- [Document format](Document-format-bake): the `.bake` package, migrations, collected media, `.bakenode` files.

Product definition: PRD. Decisions: Decision Log. Contribution rules: Node development spec.
