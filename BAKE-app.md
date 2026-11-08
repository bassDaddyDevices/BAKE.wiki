`BAKE/BAKE/`: about 500 lines. It puts the packages together.

| File | Role |
|---|---|
| `BAKEApp.swift` | The `DocumentGroup` scene, menu commands, Settings |
| `BakeDocument.swift` | `FileDocument`: the `ProjectFile` and the collected media, read and written through `ProjectPackage` |
| `ContentView.swift` | The window: the [canvas](BakeCanvas) with its `NodeActions`, the toolbar (default folder, Collect Files, Bake All ⌘B), the status bar, the window's one file picker (audio, folders, Locate…, Import Custom Node), the save panel for Export, the [session](BakeSession), preview playback, and the library and media cache |
| `BakeStatusBar.swift` | Bake progress, results and cancel |
| `SettingsView.swift` | Output device, animated card pictures, embedding the patch in bakes, the default folder for new documents |
| `UTType+Bake.swift`, `Info.plist` | `com.bassdaddydevices.bake` (package) and `com.bassdaddydevices.bakenode` (JSON) |

The app is sandboxed with user-selected read-write file access. There's one file picker per window because SwiftUI ignores a picker nested inside another.

Flows: [bake](Bake-flow), [open and save](Open-and-save). Tests: `BAKE/BAKETests`, `BAKE/BAKEUITests`.
