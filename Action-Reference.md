# Action Reference

Complete list of all action node types available in QuickMenu.

---

## Spawn

| Node | Description |
|------|-------------|
| **SpawnActor** | Spawn an actor by class in the viewport |
| **SpawnShape** | Spawn primitive shapes (Cube, Sphere, Cylinder, Cone, Plane) |

## Viewport

| Node | Description |
|------|-------------|
| **SetViewMode** | Set viewport rendering mode (Lit, Unlit, Wireframe, Detail Lighting, Lighting Only, Light Complexity, Shader Complexity, and more) |
| **ToggleSnap** | Toggle location, rotation, or scale grid snapping |
| **GridSize** | Increase or decrease the grid snap size |
| **ViewportView** | Set viewport to Perspective, Top, Front, Side, or other orthographic views |
| **ShowFlag** | Toggle viewport show flags (Collision, Navigation, Fog, Bounds, Particles, etc.) |
| **ViewportLayout** | Change viewport pane layout (1, 2, 3, or 4 panes) |

## Transform

| Node | Description |
|------|-------------|
| **TransformMode** | Set gizmo mode (Translate, Rotate, Scale) |
| **CoordSpace** | Set coordinate space (World, Local, Parent) |
| **SelectOp** | Select All, None, or Invert selection |
| **ResetTransform** | Reset transform components or snap to grid |
| **AlignOp** | Snap and align actors |
| **PivotOp** | Pivot manipulation tools |

## Play & Simulation

| Node | Description |
|------|-------------|
| **PlayOp** | Play In Editor, Simulate, Stop, Pause, Resume, Eject, Possess |

## Editor Commands

| Node | Description |
|------|-------------|
| **ConsoleCommand** | Execute any arbitrary console command |
| **EditorCommand** | Toggle Grid, Realtime, Stats, Fullscreen, Game View, Immersive Mode, and more |
| **EditorMode** | Switch editor modes (Select, Landscape, Foliage, Mesh Paint, Modeling, Fracture, Placement) |

## Panels

| Node | Description |
|------|-------------|
| **OpenPanel** | Open editor panels (Viewport, Details, Outliner, Content Browser, Output Log, World Settings, etc.) |
| **PanelInstance** | Add or close multi-instance panels |

## Build

| Node | Description |
|------|-------------|
| **Build** | Build operations (All, Lighting, Navigation, Geometry, HLODs, Texture Streaming, Live Coding) |

## Level & Assets

| Node | Description |
|------|-------------|
| **LevelOp** | Level management (New, Open, Save, Save All, Import, Export, Fix Up Redirectors) |

## Actor Operations

| Node | Description |
|------|-------------|
| **ActorOp** | Actor operations (Focus, Pilot, Group, Ungroup, Lock, Unlock, Hide, Unhide, Snap to Floor) |

## Edit

| Node | Description |
|------|-------------|
| **EditOp** | Undo, Redo, Duplicate, Delete, Copy, Paste, Open Settings, Open Preferences, Open Plugins |

## Properties

| Node | Description |
|------|-------------|
| **PropertyToggle** | Toggle actor properties (Mobility, Collision, Physics, etc.) |

## Blueprint

| Node | Description |
|------|-------------|
| **BP_AddComponent** | Add a component to a Blueprint |
| **BP_ComponentOp** | Component operations (Delete, Duplicate, Rename, Make Root, Detach) -- *UE 5.0+* |
| **BP_ComponentProperty** | Set component properties (Mobility, Visibility, Collision, Physics) -- *UE 5.0+* |
| **BP_AddGraph** | Add Function, Macro, or Event Dispatcher |
| **BP_AddVariable** | Add typed variable (Bool, Byte, Int, Float, Vector, Rotator, Transform, String, Name, Text, Object, Class, Struct, Enum, Array, Set, Map) |
| **BP_MyBlueprintOp** | My Blueprint operations (Delete, Rename, Delete Unused Variables) |
| **BP_Interface** | Implement or remove Blueprint interfaces |
| **BP_CompileOp** | Compile, Debug, Navigation (Breakpoints, References, Parent, Settings) |

## Navigation

| Node | Description |
|------|-------------|
| **GoToWheel** | Navigate to another wheel by name |

## Bookmarks

| Node | Description |
|------|-------------|
| **BookmarkOp** | Set, Jump to, or Clear viewport bookmarks (0--9) |

## Scalability

| Node | Description |
|------|-------------|
| **ScalabilityOp** | Set engine scalability levels (Low, Medium, High, Epic, Cinematic) |

## Material Editor

| Node | Description |
|------|-------------|
| **MaterialOp** | Apply changes, Refresh, Delete, Clean unused, Toggle preview/stats, Set preview shape |

## Sequencer

| Node | Description |
|------|-------------|
| **SequencerOp** | Playback controls, Speed, Auto-Key, and more |

## Static Mesh Editor

| Node | Description |
|------|-------------|
| **StaticMeshOp** | Collision, LOD, Sockets, Nanite, Refresh, Save |

## Niagara

| Node | Description |
|------|-------------|
| **NiagaraOp** | Compile, Reset, Looping, Speed, Save -- *requires Niagara plugin* |

## PCG (Procedural Content Generation)

| Node | Description |
|------|-------------|
| **PCGOp** | Execute, Clean, Flush, Refresh, Debug |

## Custom Code

| Node | Description |
|------|-------------|
| **CustomCode** | Execute inline Python scripts with support for dynamic labels and visibility conditions -- *requires Python Editor Script Plugin* |

---

## Switch Nodes (Context Routing)

These nodes route execution flow based on the current editor state. They are not actions -- they determine *which* wheel to show.

| Node | Routes based on | Options |
|------|----------------|---------|
| **SwitchEditorContext** | Active editor tab | 48+ contexts (Level Editor, Blueprint, Material, Niagara, PCG, Sequencer, Static Mesh, and many more) |
| **SwitchEditorMode** | Active editor mode | Select, Landscape, Foliage, Mesh Paint, Modeling, Fracture, Placement |
| **SwitchSelectionCount** | Number of selected actors | Custom count thresholds (0, 1, 2, etc.) |
| **SwitchActorClass** | Selected actor's class | Any AActor subclass |
| **SwitchBlueprintContext** | Blueprint editor section | Components, EventGraph, ConstructionScript, Defaults, Custom |
