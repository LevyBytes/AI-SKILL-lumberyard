# Customizing Lumberyard Editor, Using The Top Toolbar, Lumberyard Asset File Types

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Customizing Lumberyard Editor; Using the Top Toolbar; Lumberyard Asset File Types.

## Customizing Lumberyard Editor

### Customizing Lumberyard Editor

Tailor your workspace by rearranging how windows and tools dock, choosing which toolbars and menus show, and tweaking the global editor settings.

**Note**
To resize the toolbar icons, open the `Editor.cfg` file and set a value for the `ed_toolbarIconSize` parameter. Out of the box, the toolbar icon size sits at `0` (32 pixels).

**Topics**
+ [Docking Windows and Toolbars](#lumberyard-editor-customizing-docking)
+ [Customizing Toolbars and Menus](#lumberyard-editor-customizing-tabs)
+ [Changing Preferences](#lumberyard-editor-customizing-preferences)

### Docking Windows and Toolbars

Pull a window or toolbar across an interface element, or toward the editor's outer edges, and docking targets appear to mark where docking can happen. A target shows for each of the pane's four quadrants—top, bottom, left, and right. Docking works against any open pane, no matter whether it's already docked, floating as a tab, or split into a column or row.

**To split a row or column**
Drop the window or toolbar onto a docking target, and the row or column splits.

![[Split the column into two panes]]

**To dock a window or toolbar as a tab**
For a tabbed dock, release it over the docking target at the pane's center.

![[Dock the window into a tabbed view]]

**To dock a window or toolbar to the editor window**
To attach it to the editor window itself, release it on the outer docking target. A fresh column appears beside the existing one.

![[Dock the window to the editor window and create a new column]]

**To undock a window or toolbar**
To pull one loose, grab the title bar and drag the selection window clear. Stay off the docking targets so you don't redock it by mistake. A short delay before a target activates helps guard against accidental docking. Another route: right-click the title bar and pick **Undock**.

![[Undock the window from the tabbed view]]

**To prevent a window from docking**
To keep a window from docking, hold **Ctrl** down as you move it.

**To snap windows**
To snap a window into place, bring it near a stationary window. Snapping responds along the pane's top, bottom, left, and right edges.

### Customizing Toolbars and Menus

Toolbars and menus can carry your personal stamp too.

**To customize preset toolbars or create custom toolbars and menus**

1. Right-click the top toolbar and choose **Customize**.

1. Within the **Customize** window, under **Toolbars**, create, rename, and delete your custom toolbars and menus, or restore them to their default settings.
![[Toolbars tab in the Customize window]]

1. On the **Commands** tab, drag and drop menu commands onto whichever menu category you like.
![[Commands tab in the Customize window]]

### Changing Preferences

Adjust the default settings to shape the editor's appearance and behavior.

**To customize the look and features of Lumberyard Editor**
+ In Lumberyard Editor, choose **Edit**, **Editor Settings**, **Global Preferences**.
![[General Settings tab in the Preferences window]]

### General Settings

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
| **Enable New Viewport Interaction Model (EXPERIMENTAL)** | Swaps in a new interaction model for the viewport, replacing the old one. For more information, see [Working with the Viewport Interaction Model](working-with-viewport-interaction-model.md). |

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
| Append numeric value to slices | Tacks a number onto the slice file name automatically. As an example, building a slice from an entity called *NewSlice* yields a slice named `NewSlice001.slice`.  For more information, see [Creating a Slice](component-slices-creating.md). |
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

### Viewport

The viewport's default settings are open to change.

**General**

| Parameter | Description |
| --- | --- |
| Synchronize 2D Viewports | Keeps the 2D viewports in sync so they move and match one another. |
| Perspective View FOV | Sets the viewport's field of vision. |
| Perspective View Aspect Ratio | Sets the aspect-ratio length for the viewport, with height = `1`. |
| Enable Right-Click Context Menu | Turns on the context menu that a right-click inside the viewport brings up. |
| Show 4:3 Aspect Ratio Frame | Draws a 4:3 aspect-ratio frame marking what's visible in game mode. |
| Highlight Selected Geometry | Highlights whatever geometry is selected. |
| Highlight Selected Vegetation | Highlights whatever vegetation is selected. |
| Highlight Geometry on Mouse Over | Highlights geometry as you hover over it. |
| Hide Cursor when Captured | Toggles the mouse pointer's visibility inside the viewport. |
| Drag Square Size | Sets the drag-square size that guards against nudging objects by accident during selection. |
| Display Object Links | Shows entity links in the viewport. |
| Display Animation Tracks | Shows the animation path of any objects in the Track View, where one line equals one frame. |
| Always Show Radii | Shows certain entities' radius, their area of effect. |
| Always Show Prefab Bounds | Shows the prefab boundary helpers. |
| Always Show Prefab Objects | Shows the prefab object helpers. |
| Show Bounding Boxes | Draws a bounding box around every object. |
| Always Draw Entity Labels | Shows entity names. |
| Always Show Trigger Bounds | Shows the trigger boundary helpers. |
| Show Object Icons | Shows object icons. |
| Scale Object Icons with Distance | Sizes object icons according to distance. |
| Show Helpers of Frozen Objects | Shows the helper icons for frozen objects. |
| Fill Selected Shapes | Highlights the interior of a selected shape. |
| Show Snapping Grid Guide | Shows the grid within the viewport. |
| Display Dimension Figures | Shows the measured dimensions of selected assets; helpers must be enabled. |
| Swap X/Y Axis | Flips the x-axis and y-axis. |
| Map Texture Resolution | Sets the resolution of the displayed map. |
| Enabled | Shows object names. |
| Distance | Sets how far away text labels stay visible. |
| Prefab Bounding Box | Sets the color of the prefab bounding box. |
| Group Bounding Box | Sets the color of the group bounding box. |
| Entity Bounding Box | Sets the color of the entity bounding box. |
| Bounding Box Highlight Alpha | Sets how much highlight alpha is applied to the bounding box. |
| Geometry Color | Sets the geometry color. |
| Solid Brush Geometry Color | Sets what color solid brush geometry takes on. |
| Geometry Highlight Alpha | Sets how much highlight alpha is applied to the geometry. |
| Child Geometry Highlight Alpha | Sets how much highlight alpha is applied to the child geometry. |

**Movement**

| Parameter | Description |
| --- | --- |
| Camera Movement Speed | Sets the speed of every movement in the viewport. |
| Camera Rotation Speed | Sets how fast movement happens while you steer the viewport camera. |
| Fast Movement Scale | Sets the camera-speed multiplier; a value of two, for example, doubles how fast the camera moves. |
| Wheel Zoom Speed | Sets how fast the camera zooms via the mouse wheel. |
| Invert Y Axis | Flips the direction the camera travels on the y-axis when you hold the right mouse button and move the mouse up or down. |
| Invert Pan | Flips the direction the camera travels when you hold the middle mouse button and move the mouse left or right. |

**Gizmos**

| Parameter | Description |
| --- | --- |
| Size | Sets the size of the xyz-axes gizmo. |
| Text Labels | Shows the xyz-axes labels. |
| Max Count | Caps how many xyz-axes gizmos can appear on screen at once. |
| Helpers Scale | Sets the size of on-screen helpers, including AIAnchors, Tagpoints, and CoverSurfaces. |
| Tagpoint Scale Multiplier | Sets the scale of the tagpoint helper sphere along with the base helper scale value. |
| Ruler Sphere Scale | Sets the locator-sphere size when the **Ruler** tool is in use. |
| Ruler Sphere Transparency | Sets how transparent the locator sphere is when the **Ruler** tool is in use. |

**Debug**

| Parameter | Description |
| --- | --- |
| Show Mesh Statistics | Shows level-of-detail data, such as tris and verts, for selectable objects. |
| Warning Icons Draw Distance | Sets how far out warning icons appear in the viewport. |
| Show Scale Warnings | Shows an icon and warning text on objects that were scaled. |
| Show Rotation Warnings | Shows an icon and warning text on objects that were rotated. |

### Experimental Features

The default settings for experimental features such as total illumination are open to change.

**Lighting Settings**

| Parameter | Description |
| --- | --- |
| Total Illumination | Turns on the total illumination lighting feature |

## Using the Top Toolbar

### Using the Top Toolbar

****

| --- |
| The tools and features covered in this topic are legacy. To keep legacy tools available in Lumberyard Editor, switch off the CryEntity Removal gem by way of the Project Configurator or the command line. Background on legacy features lives in the Lumberyard Legacy Reference. |

Lumberyard Editor ships with a toolbar that puts the editor's various tools and features within easy reach. By default it sits docked along the top of the editor, but you're free to redock it vertically against an edge or pull it loose entirely. Tailoring it is a matter of right-clicking any spot on the toolbar and picking **Customize** from the context menu. From there you decide which toolbars, views, or modes show up, and you can attach commands to a toolbar as well.

You can reach Lumberyard's tools and features through any of these routes:
+ Toolbar buttons
+ Tools menu
+ Keyboard shortcuts

Details on the bottom toolbar are covered under Using the Bottom Toolbar.

### EditMode Toolbar

The **EditMode** toolbar gathers a range of tools meant for everyday level editing:
+ **A** – Revert or apply the last command
+ **B** – Link or unlink the selected object
+ **C** – Filter what you can select in the viewport: all, brushes, no brushes, entities, prefabs, areas, shapes, AI points, decals, solids, or no solids
+ **D** – Use the translation tools to select, move, rotate, or scale an object or object type; and select or rotate a terrain area
+ **E** – Select the reference coordinate system
+ **F** – Specify the axis constraint by locking on the x-, y-, or z-axis or xy-plane
+ **G** – Use the object placement tools to follow the terrain, snap to objects, snap to grid, snap to angle, or show the ruler
+ **H** – Use the asset organization tools to open the object selector, create a selection, delete a selection, save selected objects, or load selected objects
+ **I** – Select the current layer

### Object Toolbar

For aligning and manipulating objects, the **Object** toolbar offers this set of tools:
+ **A** – Go to the selected object
+ **B** – Align the selection to an object by choosing the source object, clicking the tool, and then clicking the target object
+ **C** – Align the object to the grid
+ **D** – Set the object's height
+ **E** – Align the object to the terrain surface normal (press and hold **Ctrl** for object surface normal alignment)
+ **F** – Freeze or unfreeze the selected object
+ **G** – Apply vertex snapping for the selected object
+ **H** – Reset or get the physics state for the selected object or simulate physics on the selected object

When the target object you're aligning to carries an altered scale or rotation, that altered configuration transfers to the original object together with the position data. You can override this by holding one of these keys (alone or combined) as you select the original object:
+ **Ctrl** – Align the object to the bounding box
+ **Alt** – Use the object's existing rotation
+ **Shift** – Use the object's existing scale

### Editors Toolbar

Reaching the various editor tools is what the **Editors** toolbar is for:
+ **A** – Open the **Asset Browser**
+ **B** – Open the **Layer Editor**
+ **C** – Open the **LOD Generator**
+ **D** – Open the **Material Editor**
+ **E** – Opens **Geppetto**
+ **F** – Open the **Mannequin Editor**
+ **H** – Open the **AI Debugger**
+ **I** – Open the Track View
+ **J** – Open the **Audio Controls Editor**
+ **K** – Open the **Terrain Editor**
+ **L** – Open the **Terrain Texture Layers** editor
+ **M** – Open the **Particle Editor**
+ **N** – Open the **Time of Day** editor
+ **O** – Open the **Sun Trajectory Tool**
+ **P** – Open the **Database View**
+ **Q** – Open the **UI Editor**

### Substance Toolbar

A single button on the **Substance** toolbar launches the **Substance Editor**.

## Lumberyard Asset File Types

### Lumberyard Asset File Types

The tables that follow list the asset data file types Lumberyard supports.

Lumberyard handles the `.xml` format along with these image formats:
+ `.bmp`
+ `.jpg`
+ `.pgm`
+ `.png`
+ `.raw`
+ `.r16`
+ `.tga`
+ `.tif`

**3D Art Asset File Types**

Static geometry relies on the following formats:

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.cgf (Static Geometry File) | DCC tool | Holds static geometry data — grouped triangles, tangent spaces, vertex colors, physics data, and spherical harmonics data. |
| *.chr (Character Asset File) | DCC tool | Serves as the base character that animations are built on. |
| *.cdf (Character Definition File) | Lumberyard | Specifies the base character plus its attachments. Geppetto produces this file, which points back to the .chr file. |
| *skin (Character Skinned Render Mesh) | DCC tool | Carries skinned character data, including the mesh, vertex weighting, vertex colors, and morph targets. |
| *.fbx (Filmbox File) | DCC Tool | Stores mesh, material, camera, and animation data, and bridges DCC tools so they interoperate. |
| *.scenesettings (Scene Settings File) | Lumberyard | Keeps the configuration and rules settings derived from an .fbx file. |
| *.abc (Alembic Cache File) | DCC tool | Stores baked geometric data that is application-independent and not procedural — baked meshes plus their materials, for example. |
| *.cax (CAD/CAE Exchange File) | Lumberyard | Holds compressed game assets read out of the .abc file and streamed in-game on demand from disk. |
| *.trb (Terrain Block File) | Lumberyard | Holds terrain data together with related level objects like water and vegetation. |

**Material and Texture File Types**

The files below feed the **Material Editor**. See Working with shaders and materials for more.

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.mtl (Material File) | DCC Tool | Holds shader and surface-type settings plus references to textures. |
| *.dds (DirectDraw Surface) | DCC tool | Holds compressed source texture files. |
| *.sbsar (Substance Files) | Allegorithmic Substance Designer | Holds procedural materials. |

**Animation File Types**

These file types drive the **Animation Editor**. See Animation Editor File Types for more.

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.actor (Actor File) | DCC tool | A character carrying at least one bone. |
| *.motion (Motion File) | DCC tool | Single animation clips for a character — walk, run, and the like. |
| *.motionset (Motion Set File) | Lumberyard | Holds a character's list of motion files. As an example, a motion set called Run.motionset might bundle the run.motion, sprint.motion, and jog.motion files. |
| *.animgraph (Animation Graph File) | Lumberyard | Holds the state machines, transitions, conditions, blend trees, and similar. |
| *.assetinfo (Asset Info File) | Lumberyard | Holds the configuration and settings for the .actor and .motion files. Either Animation Editor or the FBX Settings tool can generate it. |

**Audio Asset File Types**

The audio system uses these file types. See Adding Audio and Sound Effects for more.

****

| File Type | Where Created | Description |
| --- | --- | --- |
| *.bnk (Soundbank File) | Audiokinetic Wwise | Holds compiled sound data and metadata. |
| *.wem (Encoded Media File) | Audiokinetic Wwise | A compiled, streamable audio file. |
