# Using The Menu Bar

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

### Using the Menu Bar

****

| --- |
| This topic references tools and features that are [legacy]. To work with legacy tools in Lumberyard Editor, turn off the [CryEntity Removal gem] by way of the [Project Configurator] or the [command line]. For more on legacy features, see the [Lumberyard Legacy Reference]. |

Lumberyard Editor's main menu bar opens up the features and tools for designing, running, and deploying your game, plus working with outside tools and tracking down online information. You can get at the available features and tools through the menus, the toolbar buttons, or the keyboard. Pause over a button to see its tool tip. Several editors and tools come with keyboard shortcuts. For the full list, see [Using Keyboard Shortcuts](lumberyard-editor-shortcut-keys.md).

![[Lumberyard Editor main menu bar.]]

These are the categories of features and functionality on the main menu bar.

****

| Menu Item | Description |
| --- | --- |
| File | Handle your level and project resource files along with other file management tools. |
| Edit | Pick objects in your level and change them. |
| Game | Run operations affecting the whole game. |
| Tools | Open an assortment of editors and specialty tools. |
| AWS | Configure Amazon Web Services and handle your profile. |
| Help | Find details about this Lumberyard version and how to work with it. |

### File

Through the **File** menu you handle your game project—opening and saving level files, viewing a log file, and editing your project's settings.

![[Lumberyard Editor File menu]]

****

| File Menu Item | Description |
| --- | --- |
| New | Build a fresh level. For more information, see [Creating a New Level](level-create.md). |
| Open | Move to a different level within your project. |
| Open Recent | Reopen a level you had open lately. |
| Save | Write your edits into the level file. |
| Save as | Make a copy of the current level under a fresh name. |
| Save Level Resources | Refresh every asset with the edits made in the open level. |
| Save Level Statistics | Write the open level's statistics out to an .xml file. |
| Save Modified External Layers | Write out only those external layers changed since the previous save. |
| Project Settings | Open additional file management tools:[[See the AWS documentation website for more details]] |
| Show Log File | Display the log file holding all console text in a .log file within the project's directory. |
| Upgrade Legacy Entities | Open the Legacy Converter tool to turn your legacy entities into components editable in Lumberyard Editor. For more information, see [Converting Entities with the Legacy Converter](component-entity-data-converter.md). |
| Exit | Quit Lumberyard Editor. The prompt lets you save anything changed since the previous save. |

### Edit

Through the **Edit** menu you select and work with objects—undoing and redoing actions, and selecting and hiding objects.

![[Lumberyard Editor edit menu]]

****

| Edit Menu Item | Description |
| --- | --- |
| Undo | Roll back the most recent action. |
| Redo | Reapply the most recent action. |
| Duplicate | Make a copy of the selected object |
| Delete | Take the selected object out of the level while its base object stays available in the Asset Browser. |
| Select All | Mark every visible, unlocked object as selected so you can change or apply settings. |
| Deselect All | Drop focus from whatever objects are presently selected. |
| Next Selection Mask | Move to the next selection mask. |
| Invert Selection | Flip the selection from the currently chosen objects over to the rest of the available ones. |
| Hide Selection | Mark the selected object invisible. |
| Show Selection | Mark the selected object visible. |
| Show Last Hidden | Undo the visibility change on the most recently hidden object. |
| Unhide All | Mark every invisible object visible. |
| Group | Treat several selected objects as one set you can manipulate and modify; the viewport draws a green box around them. |
| Modify | Open a submenu of actions. See the [Modify](#lumberyard-editor-menus-modify) section. |
| Lock Selection | Mark the selected object frozen; frozen objects can't be edited. |
| Unlock All | Make every frozen object editable again. |
| Rename Object(s) | Brings up a dialog box for entering a new name. Rename several objects together and each one gets a number appended. |
| Set Object(s) Height | Brings up a dialog box for entering a height (in meters) over the terrain. |
| Editor Settings | See the [Editor Settings](#lumberyard-editor-menus-config-spec) section. |

### Group

Through the **Group** menu you apply edits to several objects as a unit, such as grouping and ungrouping them.

![[Lumberyard Editor Group submenu of the Edit menu.]]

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

![[Lumberyard Editor Modify submenu of the Edit menu]]

****

| Modify Menu Item | Description |
| --- | --- |
| Link | Build hierarchies among objects. |
| Unlink | Sever the link between connected objects. |
| Align | Open a submenu of options for positioning an object against the grid, against a second object, or against the selected surface, which shifts the object's pivot point. Align to an object whose scale or rotation was modified and the original object adopts those modified settings together with the position data. To override this, hold the keys below (singly or combined) as you select the original object:[[See the AWS documentation website for more details]] |
| Constrain | Confine an object's movement to the XYZ axes, the XY planes, or the surface of terrain and objects. |
| Snap | Set an object onto the grid or a rotational increment. |
| Transform Mode | Opens a submenu for applying the changes below to an object:[[See the AWS documentation website for more details]] |
| Convert to | Turn the selected object into a different entity type: brush, geometry entity, designer object, static entity, game volume, or component entity. For more information, see the [Converting Entities with the Legacy Converter](component-entity-data-converter.md). |
| Fast Rotate | Spin the selected object rapidly around the chosen axis or by the degree value you set in Rotate Angle. |
| Sub Object Mode | With the Edit Mesh function on, select and edit the object's geometry components. |
| Save Object(s) | Write the edits to the selected objects into the file. |
| Load Object(s) | Bring up the dialog box for browsing and picking objects from the game directory. |
| Update Procedural Vegetation | Reapply the settings held in the .sbsar files. |

### Editor Settings

Through the **Editor Settings** menu you tailor how you edit.

![[Lumberyard Editor Editor Settings of the Edit menu]]

****

| Editor Settings Menu Item | Description |
| --- | --- |
| Global Preferences | Change the global settings governing Lumberyard Editor and its tools. For more information, see [Changing Preferences](lumberyard-editor-customizing.md#lumberyard-editor-customizing-preferences). |
| Graphics Performance | Pick your preferred display setting: [[See the AWS documentation website for more details]] |
| Keyboard Customization | Set up toolbars, menus, and keyboard shortcuts. Your keyboard settings are customizable, and saved custom layouts can be imported or exported. |

### Game

Through the **Game** menu you build and test improvements to your game project.

![[Lumberyard Editor Game menu]]

****

| Game Menu Item | Description |
| --- | --- |
| Play Game | Flip into game mode (runtime). Press Esc to come back to edit mode. |
| Enable Physics/AI | Turn physics and AI on in your level so the PhysX system runs when the event bus and handlers aren't specified. For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md). |
| Export to Engine | Write the level data out to a level.pak file so the level can be played in game mode. |
| Export Selected Objects | Write the selected geometry to an .obj or .fbx file so other entities can use it. |
| Export Occlusion Mesh | Write out the occlusion mesh so other entities can apply it. |
| Terrain Collision | Switch on or off whether the camera rides the terrain surface and stays above it instead of flying beneath. |
| Edit Equipment Packs | Bring up the Edit Equipment Packs window where an actor's equipment can be added, removed, renamed, or reordered. |
| Toggle SP/MP GameRules | Switch the game rules between single-player and multiplayer. |
| Synchronize Player with Camera | Place the player's position in relation to the camera's position. |
| AI | Submenu for artificial intelligence options. See the [AI](#lumberyard-editor-menus-ai) section. |
| Audio | Submenu for sound options. See the [Audio](#lumberyard-editor-menus-audio) section. |
| Clouds | Submenu available once the project includes the Sky Clouds gem. See the [Clouds](#lumberyard-editor-menus-clouds) section. |
| Prefabs | Submenu for the legacy form of slices. See the [Prefabs](#lumberyard-editor-menus-prefabs) section. |
| Terrain | Submenu for handling the terrain. See the [Terrain](#lumberyard-editor-menus-terrain) section. |
| Debugging | Submenu of options for reloading particular files and for checking errors. See the [Tools](#lumberyard-editor-menus-tools) section. |

### AI

Through the **AI** menu you handle AI settings, including generating AI navigation and refreshing the level's AI system. For more information, see the **[Navigation Area](component-nav-area.md)** component.

![[Lumberyard Editor Artificial Intelligence (AI) submenu of the Game menu]]

****

| AI Menu Item | Description |
| --- | --- |
| Generate All AI | Builds the AI navigation, covering triangulation, 3D navigation volumes, flight navigation, and waypoints. |
| Generate Triangulation | Builds just the triangulation of the navigation mesh used on outdoor levels. |
| Generate 3D Navigation Volumes | Builds just the 3D navigation data for 3D volumes that alien AI agents use; an AINavigationModifier with a Volume navigation type defines those volumes. |
| Generate Flight Navigation | Builds just the 2.5D navigation data for volumes that flying AI agents use; an AINavigationModifier with a Flight navigation type defines those volumes. |
| Generate Waypoints | Builds just the links for indoor waypoints. |
| Validate Navigation | Inspect the generated data for assorted issues and raise warnings whenever it spots them (misplaced objects, forbidden areas that overlap, or corruptions, say). |
| Clear All Navigation | Strip the triangulation, 3D navigation volumes, flight navigation, and waypoint data out of the level. |
| Generate Spawner Entity Code | Look for AI entity classes and produce an .ent file per class; tie an entity class name to that entity's Lua base file. |
| Generate 3D Debug Voxels | Produce debugging info for volume navigation regions whenever the ai_DebugDraw console variable is on. |
| Create New Navigation Area | Make a navigation area. |
| Request a full MNM rebuild | Run a complete rebuild of every multi-layer navigation mesh (MNM) data set. Do this now and then while the Continuous Update feature stays off (see below). |
| Show Navigation Areas | Switch on blue shading that marks MNM areas on the terrain within the viewport. |
| Add Navigation Seed | Place an entity marking points of off-mesh accessibility for an MNM. |
| Continuous Update | Turn on automatic MNM data updates. While it's off, you have to pick Request a full MNM rebuild for the mesh data to refresh. |
| Visualize Navigation Accessibility | Shade spots the AI agent can't reach in red and reachable spots in blue within the viewport. |
| View Agent Type | Pick from a submenu of agent types such as MediumSizedCharacters. Further agent types can be added to the navigation.xml file under the lumberyard_version\dev\your_project\scripts directory. |
| Generate Cover Surfaces | Produce the data marking spots usable for hiding and steering clear of danger. |
| AIPoint Pick Link | Merge AI navigation modifier points. |
| AIPoint Pick Impass Link | Limits AI navigation modifier points so AI won't walk across the points. |

### Audio

Through the **Audio** menu you halt every sound or refresh the audio.

![[Lumberyard Editor Audio submenu of the Game menu]]

****

| Audio Menu Item | Description |
| --- | --- |
| Stop All Sounds | Mute every sound playing in the level. |
| Refresh Audio | Push the settings back onto all the level's sounds. |

### Clouds

Through the **Clouds** menu you build, open, close, and delete your own cloud assets. The [Sky Clouds Gem](gems-system-gem-cloud.md) must be turned on for the project. For more information, see [Sky Clouds Gem](gems-system-gem-cloud.md).

![[Lumberyard Editor Clouds submenu of the Game menu with Sky Clouds gem enabled.]]

****

| Clouds Menu Item | Description |
| --- | --- |
| Create | Make a new cloud asset. |
| Destroy | Delete a custom cloud asset. |
| Open | Bring up the selected cloud asset. |
| Close | Shut the selected cloud asset. |

### Prefabs

Through the **Prefabs** menu you edit CryEntities held in the prefab library.

**Note**
Slices are the recommended alternative. For more information, see [Working with Slices](component-slices.md).

![[Lumberyard Editor Prefabs submenu of the Game menu.]]

****

| Prefabs Menu Item | Description |
| --- | --- |
| Create Prefab from Selected Object(s) | Build a prefab out of the selected objects. |
| Add Selected Object(s) to Prefab | Put the selected objects into the prefab. |
| Clone Selected Object(s) | Duplicate the selected objects. |
| Extract Selected Object(s) | Pull the selected objects out of the prefab. |
| Open All | Bring up every prefab. |
| Close All | Shut every prefab. |
| Reload All | Refresh every prefab. |

### Terrain

Through the **Terrain** menu you make changes that affect the game world and how the terrain looks.

![[Lumberyard Editor Terrain submenu of the Game menu.]]

****

| Terrain Menu Item | Description |
| --- | --- |
| Generate Terrain Texture | Build the terrain surface texture in compressed form into the terraintexture.pak file; without this step, terrain-painter edits won't show in game mode. |
| Generate Terrain | Bring up the Terrain Editor to build terrain for the level. |
| Edit Terrain | Bring up the Terrain Editor to change the terrain settings. |
| Export/Import Megaterrain Texture | Write out or pull in a megaterrain texture—a diffuse texture whose detail shifts as the camera nears the terrain. |
| Export Terrain Block | Write a portion of the terrain to a terrain block .trb file. |
| Import Terrain Block | Pull in terrain from a saved .trb file. |
| Resize Terrain | Bring up the Terrain Resize tool to change the terrain size. |
| Terrain Modify | Level off or smooth the terrain. |
| Edit Vegetation | Bring up the Vegetation section on the Terrain tab of the Rollup Bar so you can change the vegetation. |
| Paint Layers | Bring up the Layer Painter section on the Terrain tab of the Rollup Bar so you can change the layer's settings. |
| Refine Terrain Texture Tiles | Split the terrain tiles into smaller pieces. |
| Export Terrain Area | Write the selected terrain area to an .obj or .fbx file. |
| Export Terrain Area with Objects | Write the selected terrain area plus every object inside it to an .obj or .fbx file. |

### Debugging

Through the **Debugging** menu you reload scripts, textures, geometry, and terrain. Further debugging choices cover configuring user commands and scanning the level for errors.

![[Lumberyard Editor Debug submenu of the Game menu.]]

****

| Debugging Menu Item | Description |
| --- | --- |
| Reload Scripts | Reapply every script, or reapply them individually for actor, AI, entity, item, and UI. |
| Reload Textures/Shaders | Reapply the settings on all the textures and shaders the level uses. |
| Reload Geometry | Reapply the settings on all the geometry the level uses. |
| Reload Terrain | Reapply the settings on the chosen terrain. |
| Resolve Missing Objects/Materials | Scan the level and clear up every object and material problem. |
| Enable File Change Monitoring | Switch on tracking that spots file changes. |
| Check Object Positions | Verify where every object in the level sits. |
| Clear Registry Data | Delete the registry data kept for all custom toolbars. |
| Check Level for Errors | Assemble a list of the level's errors (such as duplicate objects and missing assets) and show it in the console window. |
| Save Level Statistics | Refresh the your_level_name.xml file under the C:\Amazon\Lumberyard\your_version\dev\Cache\your_game\pc\your_game\testresults directory with up-to-date data. |
| Compile Script | Build an entity script. |
| Reduce Working Set | Cut down memory use. |
| Update Procedural Vegetation | Apply the edits made to the procedural vegetation. |
| Configure Toolbox Macros | Bring up the Tools Configuration window to set up shortcuts for the console commands. |
| Toolbox Macros | Show the shortcuts you made in the console alongside Lumberyard Editor commands. |
| Script Help | Bring up the Script Help window to see a list of commands, descriptions, and examples. |

### Tools

Through the **Tools** menu you reach Lumberyard Editor's tools and plugins. For more information, see [Lumberyard Editors and Tools](lumberyard-tools.md).

![[Lumberyard Editor Tools menu]]

### View

Through the **View** menu you adjust Lumberyard Editor's layout and viewport.

![[Lumberyard Editor View menu]]

****

| View Menu Item | Description |
| --- | --- |
| Center on Selection | Pick an object to zoom in on its bounds. Then hold Alt and drag the mouse to orbit the object, which stays centered on screen. |
| Show Quick Access Bar | Toggle the quick access bar on or off. |
| Error report | Bring up the file detailing errors. |
| Layouts | Pick or store the pane layout displayed in Lumberyard Editor: [[See the AWS documentation website for more details]] |
| Viewport | Submenu for the Perspective panel. See the [Viewport](#lumberyard-editor-menus-viewport) section. |
| Refresh Style | Reapply the editor's stylesheet. |

### Viewport

Through the **Viewport** menu you tweak settings that govern how the display behaves for laying out levels, placing entities, and manipulating objects. For more information, see [Using the Viewport](lumberyard-editor-viewport.md).

![[Lumberyard Editor Viewport submenu of the View menu.]]

****

| Viewport Menu Item | Description |
| --- | --- |
| Wireframe | Turn the wireframe view on or off. |
| Ruler | Bring in a tool for gauging the distance between two points. |
| Grid Settings | Adjust grid-line spacing, angle snapping, and the rotation and translation settings. |
| Configure Layout | Pick a preconfigured layout. |
| Goto Coordinates | Give the camera an XYZ position and send the camera there. |
| Center on Selection | Jump to whichever object is selected in the viewport. |
| Goto Location | Jump to one of 10 predefined viewport locations. |
| Remember Location | Store as many as 10 viewport locations. |
| Change Move Speed | Adjust how fast every object in the level moves. |
| Switch Camera | Swap the viewport's camera: [[See the AWS documentation website for more details]] |
| Show/Hide Helpers | Toggle all helper objects on or off. |

### AWS

Through the **AWS** menu you register for an Amazon Web Services (AWS) account, stand up services with Cloud Canvas and Amazon GameLift, and launch the **Cloud Gem Portal**.

![[Lumberyard Editor Amazon Web Services (AWS) menu.]]

****

| AWS Menu Item | Description |
| --- | --- |
| Credentials manager | Create or modify an AWS profile. |
| Cloud Canvas | Pick a deployment or read more in [Understanding Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md) or [Using Dynamic Content Manager](cloud-canvas-cloud-gem-dc-manager.md). |
| Commerce | Learn the steps for getting your game onto Amazon's Digital Software store via [Merch by Amazon] or [Publishing on Amazon]. |
| GameLift | Reach the Amazon GameLift console or read up on the AWS-built game-server hosting and matchmaking solution. |
| Open AWS Console | Launch the AWS Management Console to reach Amazon Cognito for user management; Amazon DynamoDB, a NoSQL database; Amazon S3 for cloud storage; and AWS Lambda for serverless computing. |

### Help

Through the **Help** menu you search the Lumberyard documentation, open Lumberyard tutorials and resources, and check information about Lumberyard Editor.

![[Help menu]]

****

| Help Menu Item | Description |
| --- | --- |
| Search documentation | Enter keywords to look through the Lumberyard documentation. |
| Getting Started | Bring up the [Amazon Lumberyard Getting Started Guide]. |
| Tutorials | Bring up the Amazon GameDev Tutorials website for written and video tutorials. |
| Documentation | Pick from this documentation:  [[See the AWS documentation website for more details]] |
| GameDev Resources | Pick from these resources:  [[See the AWS documentation website for more details]] |
| Give Us Feedback | Mail feedback to the Lumberyard email alias. |
| About Lumberyard | See copyright, build, and version details for Lumberyard Editor. |
