# Asset Browser: Asset Browser, Asset Memory Analyzer Gem, Overview, Asset Browser, Drag and Drop

<a id="source-asset-browser-asset-memory-analyzer-gem"></a> <a id="source-overview"></a> <a id="source-asset-browser"></a> <a id="source-asset-browser-1"></a> <a id="source-drag-and-drop"></a>

By presenting every project asset in a source folder-and-file layout, the **Asset Browser** gives you fast access to and interaction with your content. Pairing the **Asset Browser** with other editor pieces — the viewport and the **Entity Inspector**, for example — can smooth out your development workflow.

Everything in the watch folders listed in your `lumberyard_version\dev\AssetProcessorPlatformConfig.ini` file shows up in the **Asset Browser**. Files you can use are drawn in white there, while files you can't — `.exe` or `.zip`, say — show up gray.

**To open the Asset Browser**

1. In Lumberyard Editor, open **Tools**, then **Asset Browser**.
Illustration: Search and view assets in your game project with the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

1. Position the **Asset Browser** window wherever it suits you in Lumberyard Editor.

Source assets appear in the **Asset Browser** alongside the products they generate — an `.fbx` file, for instance, lists its meshes and animations. That said, when a source and its product carry the same name and extension, the products stay hidden to conserve space.

**Example**
Two products come from the `WombearActor.fbx` file: an actor and a mesh.

Illustration: A WombearActor.fbx source file with two products. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

Anything that hasn't been processed or that Lumberyard Editor can't use is shown gray.

Illustration: Ignored or unprocessed files are grayed out in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

The **Asset Browser** supports the following actions:

**Contents**
+ [Drag and Drop](drag-and-drop.md)
+ [Context Menu Operations](context-menu-operations.md)
+ [Finding a Slice in the Asset Browser from the Viewport](context-menu-operations.md)
+ [Filtering](context-menu-operations.md)

### Drag and Drop

Assets can be dragged out of the **Asset Browser** and dropped into either the viewport or the **Entity Inspector**.

Dropping an asset from the **Asset Browser** onto the viewport prompts Lumberyard Editor to:
+ Spawn a fresh entity at wherever the cursor sits.
+ Attach the matching component — the one whose icon sits beside the asset in the **Asset Browser**.
+ Wire the asset into that component's property.

**Example**
Drag the `brokenrobot05.cgf` file onto the viewport and you get a new entity, a **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)** component, and the asset bound to the **Mesh asset** property over in the **Entity Inspector**.

Illustration: Dragging an asset from the Asset Browser into the viewport automatically creates an entity and assigns a Mesh asset. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

**Example**
In the **Entity Outliner** you can highlight several entities at once, then drag an asset into the **Entity Inspector**. Doing so attaches the **Mesh** component plus the matching mesh asset to all the selected entities.

Illustration: Animation showing a boulder mesh asset dragged into the Entity Inspector while three empty entities are selected in the Entity Outliner. Three boulders appear in the viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).

Dragging a file of the right type straight into a component property's field is also supported.

**Example**
Drop an asset file (`.cfg`) onto the **Material asset** field of the **Mesh** component, and the boulder in the viewport takes on the new asset.

Illustration: Animation showing a material dragged from the Asset Browser into the Entity Inspector. The material is dropped onto the Mesh component's Material override field. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)).
