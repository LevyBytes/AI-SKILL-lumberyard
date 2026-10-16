# Fbx Settings Actors Tab: Fbx Settings Actors Tab, FBX Settings Actors tab, Actors tab properties

<a id="source-fbx-settings-actors-tab"></a> <a id="source-fbx-settings-actors-tab-1"></a> <a id="source-actors-tab-properties"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

Actors are assets carrying at least one bone and possibly several skinned meshes. By default every actor in the `.fbx` file gets processed, though you can leave out individual actors by hand. A single `.fbx` file can also yield several actors at once. Each **Actor group** writes its own `.actor` file, and the resulting runtime assets appear beneath the `.fbx` file as children in **Asset Browser**.

**Contents**
+ [Actors tab properties](actors-tab-properties.md)
+ [Cloth modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-actor-tab.md#w31aac11b9c11c13c11)
+ [Comment modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-actor-tab.md#w31aac11b9c11c13c13)
+ [Coordinate system change modifier](cloth-modifier.md)
+ [Level of Detail modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-actor-tab.md#w31aac11b9c11c13c17)
+ [Material modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-actor-tab.md#w31aac11b9c11c13c19)
+ [Mesh modifier](material-modifier.md)
+ [Scale actor modifier](material-modifier.md)
+ [Skeleton optimization modifier](material-modifier.md)
+ [Skin modifier](material-modifier.md)
+ [Tangents modifier](tangents-modifier.md)

### Actors tab properties

(Figure: The FBX Settings Actors tab.)

****Add another actor****
Adds an **Actor group** for processing. Each **Actor group** writes a `.actor` file.

****Name actor****
Give the **Actor** a name. This becomes the name of the `.actor` file shown beneath the `.fbx` file as a child in **Asset Browser**.

****Select root bone****
Choose the skeleton hierarchy's root bone. The skeleton's top parent bone is picked as the default automatically, and every bone descending from the root bone gets processed.

****Select base meshes****
Choose which meshes from the `.fbx` file this **Actor group** should process. Click the **Hierarchy** icon to view the meshes found in the `.fbx` file. Tick meshes in the list to fold them into the **Actor group** and process them as visible render meshes. If the `.fbx` carries meshes meant as PhysX collider meshes, or meshes not skinned to the skeleton hierarchy you're processing, leave them out of the **Actor group** by unticking them here.
Should you have set up level-of-detail meshes for your actor by tacking `_lod0` through `_lod5` onto mesh names in the `.fbx` file, the `_lod0` meshes are picked automatically for the **Select base meshes** property.

****Add Modifier****
Modifiers layer on extra specialized options for processing assets. Click the **Add Modifier** button to view the modifiers on offer:
+ **Cloth**
+ **Comment**
+ **Coordinate system change**
+ **Material**
+ **Mesh**
+ **Scale actor**
+ **Skeleton optimization**
+ **Skin**
+ **Tangents**
A modifier may be unavailable until the gem that supplies it is enabled in your project.
