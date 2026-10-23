# Using The Menu Bar: Terrain, Debugging, Tools, View

<a id="source-terrain"></a> <a id="source-debugging"></a> <a id="source-tools"></a> <a id="source-view"></a>

Through the **Terrain** menu you make changes that affect the game world and how the terrain looks.

Illustration: Lumberyard Editor Terrain submenu of the Game menu. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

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

Illustration: Lumberyard Editor Debug submenu of the Game menu. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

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

Through the **Tools** menu you reach Lumberyard Editor's tools and plugins. For more information, see [Lumberyard Editors and Tools](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-tools.md).

Illustration: Lumberyard Editor Tools menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

### View

Through the **View** menu you adjust Lumberyard Editor's layout and viewport.

Illustration: Lumberyard Editor View menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| View Menu Item | Description |
| --- | --- |
| Center on Selection | Pick an object to zoom in on its bounds. Then hold Alt and drag the mouse to orbit the object, which stays centered on screen. |
| Show Quick Access Bar | Toggle the quick access bar on or off. |
| Error report | Bring up the file detailing errors. |
| Layouts | Pick or store the pane layout displayed in Lumberyard Editor: **Component Entity Layout** shows the **Entity Outliner**, **Entity Inspector** and **Asset Browser** beside the viewport; **Legacy Layout** shows only the **Rollup Bar** and the viewport; **Save Layout** stores the current layout; **Restore Default Layout** goes back to the default **Component Entity Layout** (see Restoring the Default Layout for Lumberyard Editor). |
| Viewport | Submenu for the Perspective panel. See the [Viewport](viewport.md) section. |
| Refresh Style | Reapply the editor's stylesheet. |
