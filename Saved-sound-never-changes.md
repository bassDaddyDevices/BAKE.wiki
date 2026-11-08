A patch saved last month must bake the same today (D-019). Three mechanisms keep it true:

1. **New nodes store every parameter.** `addNode` writes the catalog defaults into the node, so a later default change never reaches existing nodes.
2. **Frozen defaults.** When a node gains a parameter or a default changes, `ProjectMigration.frozenDefaults` writes the old behaviour into documents saved at an older schema (for example Looper `mode = once` and Envelope `repeat = once` for schema ≤ 5). The schema version then goes up ([document format](Document-format-bake)).
3. **Golden fingerprints.** `ModulationGoldenTests` holds a hash of each node's rendered output from before a change; making a control modulatable, or optimising a kernel, must leave every one alone.

Bug fixes that intentionally change sound are deliberate decisions, recorded in the Decision Log.

Related: [open and save](Open-and-save), [BakeGraph](BakeGraph).
