# Using The Menu Bar: Group, Modify, Editor Settings, Game

<a id="source-group"></a> <a id="source-modify"></a> <a id="source-editor-settings"></a> <a id="source-game"></a>

Through the **Group** menu you apply edits to several objects as a unit, such as grouping and ungrouping them.

Illustration: Lumberyard Editor Group submenu of the Edit menu. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| Group Menu Item | Description |
| --- | --- |
| Group | Treat several objects as one manipulable set. |
| Ungroup | Break apart all the objects within the chosen group. |
| Open Group | Let an object inside a set be selected and worked on apart from the group. |
| Attach to Group | Put selected objects into a group. |
| Detach from Group | Pull selected objects out of a group. |
| Hold | Stash the group's current state for now, letting you try out alternative settings. Keep the new ones, or click Fetch to revert. |
| Fetch | Brings the group back to the state you stashed with Hold. It's only available once you've placed a Hold. |

### Modify

Through the **Modify** menu you adjust the attributes and properties of objects and entities—height, alignment, material, and the like.

Illustration: Lumberyard Editor Modify submenu of the Edit menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| Modify Menu Item | Description |
| --- | --- |
| Link | Build hierarchies among objects. |
| Unlink | Sever the link between connected objects. |
| Align | Open a submenu of options for positioning an object against the grid, against a second object, or against the selected surface, which shifts the object's pivot point. Align to an object whose scale or rotation was modified and the original object adopts those modified settings together with the position data. To override this, hold the keys below (singly or combined) as you select the original object: **Ctrl** aligns to the bounding box; **Alt** keeps the object's current rotation; **Shift** keeps its current scale. |
| Constrain | Confine an object's movement to the XYZ axes, the XY planes, or the surface of terrain and objects. |
| Snap | Set an object onto the grid or a rotational increment. |
| Transform Mode | Opens a submenu for applying the changes below to an object: **Select Mode** picks an object to modify; **Move** shifts it along the axes; **Rotate** spins it about the chosen axis; **Scale** resizes it proportionally; **Select Terrain** moves the selection from the object to the terrain. |
| Convert to | Turn the selected object into a different entity type: brush, geometry entity, designer object, static entity, game volume, or component entity. For more information, see the [Converting Entities with the Legacy Converter](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-data-converter.md). |
| Fast Rotate | Spin the selected object rapidly around the chosen axis or by the degree value you set in Rotate Angle. |
| Sub Object Mode | With the Edit Mesh function on, select and edit the object's geometry components. |
| Save Object(s) | Write the edits to the selected objects into the file. |
| Load Object(s) | Bring up the dialog box for browsing and picking objects from the game directory. |
| Update Procedural Vegetation | Reapply the settings held in the .sbsar files. |

### Editor Settings

Through the **Editor Settings** menu you tailor how you edit.

Illustration: Lumberyard Editor Editor Settings of the Edit menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| Editor Settings Menu Item | Description |
| --- | --- |
| Global Preferences | Change the global settings governing Lumberyard Editor and its tools. For more information, see [Changing Preferences](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-customizing.md#lumberyard-editor-customizing-preferences). |
| Graphics Performance | Pick your preferred display setting: **PC** applies resolution-specific display settings (some values apply to DX11 only): Very High, High, Medium or Low; **OSX GL** (`osx-gl.cfg`) and **OSX Metal** (`osx-metal.cfg`) emulate macOS display settings for OpenGL and Metal graphics; **Android** and **iOS** apply resolution-specific display settings: Very High, High, Medium or Low; **Apple TV** emulates Apple TV display settings. |
| Keyboard Customization | Set up toolbars, menus, and keyboard shortcuts. Your keyboard settings are customizable, and saved custom layouts can be imported or exported. |

### Game

Through the **Game** menu you build and test improvements to your game project.

Illustration: Lumberyard Editor Game menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| Game Menu Item | Description |
| --- | --- |
| Play Game | Flip into game mode (runtime). Press Esc to come back to edit mode. |
| Enable Physics/AI | Turn physics and AI on in your level so the PhysX system runs when the event bus and handlers aren't specified. For more information, see [Working with the Event Bus (EBus) system](../../components/ebus/working-with-the-event-bus-ebus-system.md). |
| Export to Engine | Write the level data out to a level.pak file so the level can be played in game mode. |
| Export Selected Objects | Write the selected geometry to an .obj or .fbx file so other entities can use it. |
| Export Occlusion Mesh | Write out the occlusion mesh so other entities can apply it. |
| Terrain Collision | Switch on or off whether the camera rides the terrain surface and stays above it instead of flying beneath. |
| Edit Equipment Packs | Bring up the Edit Equipment Packs window where an actor's equipment can be added, removed, renamed, or reordered. |
| Toggle SP/MP GameRules | Switch the game rules between single-player and multiplayer. |
| Synchronize Player with Camera | Place the player's position in relation to the camera's position. |
| AI | Submenu for artificial intelligence options. See the [AI](ai.md) section. |
| Audio | Submenu for sound options. See the [Audio](ai.md) section. |
| Clouds | Submenu available once the project includes the Sky Clouds gem. See the [Clouds](ai.md) section. |
| Prefabs | Submenu for the legacy form of slices. See the [Prefabs](ai.md) section. |
| Terrain | Submenu for handling the terrain. See the [Terrain](terrain.md) section. |
| Debugging | Submenu of options for reloading particular files and for checking errors. See the [Tools](terrain.md) section. |
