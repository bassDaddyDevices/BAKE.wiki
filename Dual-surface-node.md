## Definition

Every node on the canvas is a card with two faces, flipped by a control in its header:

- **Page 1 — Macro panel.** Title bar, a preview (waveform or curve), the node's primary controls, its audio input/output pins, and any **spawned modulation pins** with their trim knobs.
- **Page 2 — Modulation panel.** A checklist of the node's modulatable parameters. Ticking a parameter spawns a modulation input pin and a trim knob for it on Page 1; unticking removes them (and any wire attached, with undo).

```
 PAGE 1: MACRO                       PAGE 2: MODULATION
┌─────────────────────────────┐       ┌─────────────────────────────┐
│ ● Filters          [P1|P2 ⟳]│       │ ● Filters          [P1|P2 ⟳]│
│ [frequency response plot]   │ flip  │ [x] Cutoff                  │
│ Cutoff ─────●────  1.2 kHz  │ ◄───► │ [ ] Resonance               │
│ Q      ──●───────  0.7      │       │ [ ] Drive                   │
│ (●) Mod Cutoff   Trim (○)  │       │                             │
│ (●) In            Out (●)  │       │                             │
└─────────────────────────────┘       └─────────────────────────────┘
```

Source: archived blueprint §1.3, archived strategy §1.2.

## Why it matters

It keeps the canvas uncluttered (only modulated parameters get pins) while still exposing deep modulation. Page 2 selections are **document state**: they are saved, undoable, and change the node's pin set, so the [Graph compiler](Graph-compiler) must treat spawned pins like any other input.

Note: the archived docs also listed "deep parameters" (e.g. FIR window type) on Page 2. Those are settings, not modulation targets; they live in a **Settings** section of Page 2 below the checklist (decided in M4, D-017). Only the card body flips — the header and pin rows stay put on both faces, so wires never move.

## Where it lives

[Canvas UI](Canvas-UI) (views and flip interaction) and the node model described in [Graph compiler](Graph-compiler) (pins and parameters).

## Related

- [Modulation signal](Modulation-signal)
- Node catalog

## See also

[Canvas UI](Canvas-UI), [custom node](Custom-node) (promoting a control from Page 2 to the outer card), [edit and undo](Edit-and-undo).
