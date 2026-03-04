# Getting Started

## Installation

1. Purchase QuickMenu from the [FAB Marketplace](https://www.fab.com) <!-- TODO: actual URL -->
2. Enable the plugin in **Edit > Plugins** and search for **QuickMenu**
3. Restart the editor

## Quick Start

### 1. Open the Pie Menu

Press **V** (default hotkey) anywhere in the editor to open the radial pie menu. Release **V** on a wedge to execute that action.

<!-- TODO: Add GIF of pie menu opening -->

### 2. Create a Menu Graph

Menu configuration is done through **QuickMenu Graph** assets:

1. In the **Content Browser**, right-click > **Quick Menu** > **Quick Menu Graph**
2. Double-click the new asset to open the **Graph Editor**
3. Connect nodes to build your menu

<!-- TODO: Add screenshot of graph editor -->

### 3. Set Your Active Graph

Go to **Edit > Project Settings > Plugins > Quick Menu** and select your graph in the **Active Graph** field.

### 4. Understand the Node Types

There are 4 structural node types:

| Node | Role |
|------|------|
| **Root** | Entry point of the graph. One per graph, cannot be deleted. |
| **Switch** | Routes execution based on editor context (selected actor, editor mode, active tab, selection count, blueprint context). |
| **WheelOutput** | Terminal node that defines a pie wheel. Each menu input pin = one wedge. |
| **SubMenu** | Reusable menu section. Connect to a WheelOutput or another SubMenu to create nested menus. |

### 5. Pin Types

- **Exec pins** (white) -- Execution flow routing through Switch nodes
- **Menu pins** (blue) -- Menu item connections. Unconnected pins are leaf actions; connected pins get children from SubMenu nodes.

### 6. Evaluation Flow

```
Root --> Switch nodes evaluate context --> WheelOutput --> Resolve SubMenu pins --> Build pie items --> Display
```

The graph is evaluated every time you press **V**. Switch nodes check the current editor state and route to the appropriate WheelOutput.

## Configuration

### Settings

Go to **Edit > Project Settings > Plugins > Quick Menu**:

| Setting | Description | Default |
|---------|-------------|---------|
| Active Graph | The QuickMenu Graph asset to use | None |
| Open Menu Key | Key to open the pie menu | V |
| Edit Wheel Key | Key to jump to the graph editor from the pie menu | E |
| Node Spawn Shortcuts | Keyboard shortcuts for quickly adding nodes in the graph editor | -- |

### Live Editing

You can add or remove actions directly from the pie menu without reopening the graph editor:

- **"+" wedge** -- Appears on empty pins. Click to open the action type picker and add an action.
- **X button** -- Hover over a wedge and click the X to disconnect that action.

Changes are saved to the graph asset in real-time.

<!-- TODO: Add GIF of live editing -->

### Context-Aware Menus

Use **Switch** nodes to show different wheels depending on context:

- **SwitchEditorContext** -- 48+ editor types (Blueprint, Material, Niagara, PCG, Sequencer, etc.)
- **SwitchEditorMode** -- Editor modes (Select, Landscape, Foliage, Mesh Paint, etc.)
- **SwitchSelectionCount** -- Number of selected actors (0, 1, 2+)
- **SwitchActorClass** -- Selected actor's class
- **SwitchBlueprintContext** -- Blueprint editor section (Components, EventGraph, ConstructionScript, etc.)

<!-- TODO: Add screenshot of switch node setup -->

## Next Steps

- Browse the [Action Reference](Action-Reference) to see all 40+ action types
- Check the [FAQ](FAQ) for common questions and troubleshooting
- Join the [Discord](https://discord.gg/bThEnFzy) for help and feedback
