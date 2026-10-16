# Customizing Lumberyard Editor: General Settings

<a id="source-general-settings"></a>

Both the general Lumberyard Editor settings and the file settings are open to change.

**General Settings**

| Parameter | Description |
| --- | --- |
| Show Geometry Preview Panel | Shows a preview window for whichever object is selected. |
| Hide objects by config spec | Conceals objects according to the minimal and configuration specifications. |
| Enable Source Control | Turns on Perforce version control. |
| External Layers: Save only Modified | Writes out only those external layers that changed. |
| Freeze Read-only external layer on Load | Locks the read-only external layers as the level loads. |
| Frozen layers are selectable | Lets objects on frozen layers be selected. |
| Console Background | Sets the console's background color. |
| Auto-load last level at startup | Reopens whichever level was loaded most recently. |
| Show Time in Console | Puts the time in the console window. |
| Toolbar Icon Size | Sets the toolbar icon size.  Default: `16` (32 pixels). |
| Stylus Mode | Turns on stylus mode for tablets and similar pointing devices. |
| **Enable UI 2.0 (EXPERIMENTAL)** | Switches on the refreshed user interface (UI) in Lumberyard Editor. |
| **Enable Scene Inspector (EXPERIMENTAL)** | Allows scenes inside files such as .fbx files to be inspected. |
| **Restore Viewport Camera on Game Mode Exit** | Puts the camera back to its original transform once you leave gameplay mode. |
| **Enable Legacy UI (DEPRECATED)** | Switches on the legacy user interface (UI) in Lumberyard Editor. |
| **Enable New Viewport Interaction Model (EXPERIMENTAL)** | Swaps in a new interaction model for the viewport, replacing the old one. For more information, see [Working with the Viewport Interaction Model](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-viewport-interaction-model.md). |

**Messaging**

| Parameter | Description |
| --- | --- |
| Show Welcome to Lumberyard at startup | Brings up the **Welcome to Lumberyard** dialog box on startup. |
| **Show Error: Circular dependency** | Raises an error when adding a slice instance to a target would form a cyclic asset dependency. Every other slice override is still saved. |

**Undo**

| Parameter | Description |
| --- | --- |
| Undo Levels | Caps how many times a level can be undone.  Default: `50` |
| **Undo Slice Override Saves** | Lets you undo override saves made to slices. |

**Selection**

| Parameter | Description |
| --- | --- |
| **Deep selection range** |  |
| **Stick duplicate to cursor** |  |

**Vertex Snapping**

| Parameter | Description |
| --- | --- |
| Vertex Cube Size | Sets the vertex cube size. |
| **Render Penetrated Boundboxes** | Draws penetrated bound boxes. |

**Metrics**

| Parameter | Description |
| --- | --- |
| Enable Metrics Tracking | Turns on metrics tracking. |

**Slices**

| Parameter | Description |
| --- | --- |
| **New Slices Dynamic By Default** | Marks every slice you create as dynamic. |

**Files**

| Parameter | Description |
| --- | --- |
| Append numeric value to slices | Tacks a number onto the slice file name automatically. As an example, building a slice from an entity called *NewSlice* yields a slice named `NewSlice001.slice`.  For more information, see [Creating a Slice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices-creating.md). |
| Backup on Save | Writes a backup file whenever you save. |
| Maximum Save Backups | Caps how many save backups are kept. |
| Standard Temporary Directory | Names the default temporary directory. Default = `[root]\Temp` |
| Auto Save Camera Tag Points | Stores the camera tag points you changed. |
| Scripts Editor | Names the text editor used for scripts. |
| Shaders Editor | Names the text editor used for shaders. |
| BSpace Editor | Names the text editor used for blend spaces. |
| Texture Editor | Names the program used for textures. |
| Animation Editor | Names the program used for animations. |
| Enable | Switches on auto backup. |
| Time Interval | Sets how often auto backup runs (in minutes). |
| Maximum Backups | Caps how many auto backups are kept. |
| Remind Time | Sets how often auto backup reminders appear (in minutes). |


Prerequisites: [owning Customizing Lumberyard Editor context](docking-windows-and-toolbars.md).
