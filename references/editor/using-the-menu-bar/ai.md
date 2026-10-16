# Using The Menu Bar: AI, Audio, Clouds, Prefabs

<a id="source-ai"></a> <a id="source-audio"></a> <a id="source-clouds"></a> <a id="source-prefabs"></a>

Through the **AI** menu you handle AI settings, including generating AI navigation and refreshing the level's AI system. For more information, see the **[Navigation Area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)** component.

Illustration: Lumberyard Editor Artificial Intelligence (AI) submenu of the Game menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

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

Illustration: Lumberyard Editor Audio submenu of the Game menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

****

| Audio Menu Item | Description |
| --- | --- |
| Stop All Sounds | Mute every sound playing in the level. |
| Refresh Audio | Push the settings back onto all the level's sounds. |

### Clouds

Through the **Clouds** menu you build, open, close, and delete your own cloud assets. The [Sky Clouds Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-cloud.md) must be turned on for the project. For more information, see [Sky Clouds Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-cloud.md).

Illustration: Lumberyard Editor Clouds submenu of the Game menu with Sky Clouds gem enabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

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
Slices are the recommended alternative. For more information, see [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md).

Illustration: Lumberyard Editor Prefabs submenu of the Game menu. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md)).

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
