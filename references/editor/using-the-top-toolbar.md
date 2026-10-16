# Using the Top Toolbar: Using the Top Toolbar, EditMode Toolbar, Object Toolbar, Editors Toolbar, Substance Toolbar

<a id="source-using-the-top-toolbar"></a> <a id="source-using-the-top-toolbar-1"></a> <a id="source-editmode-toolbar"></a> <a id="source-object-toolbar"></a> <a id="source-editors-toolbar"></a> <a id="source-substance-toolbar"></a>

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
