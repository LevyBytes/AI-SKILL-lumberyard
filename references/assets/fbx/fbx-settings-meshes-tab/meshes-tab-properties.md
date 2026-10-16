# FBX Settings Meshes tab

<a id="source-fbx-settings-meshes-tab-find-by-name-and-index-find-by-name-finding-the-material-name-"></a> <a id="source-overview"></a> <a id="source-fbx-settings-meshes-tab"></a> <a id="source-fbx-settings-meshes-tab-1"></a> <a id="source-meshes-tab-properties"></a>

****

| --- |
| This capability ships as a preview release and may change. |

By default, every mesh inside an `.fbx` file is consolidated into one runtime asset (`.cgf`). The **Meshes** tab lets you organize chosen meshes from the `.fbx` into mesh groups instead. Whatever you place in a single **Mesh group** is emitted as its own `.cgf` file. Once processed, those runtime assets show up beneath the `.fbx` file inside the **Asset Browser**.

**Contents**
+ [Meshes tab properties](meshes-tab-properties.md)
+ [Cloth modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-meshes-tab.md#w31aac11b9c11c11c11)
+ [Comment modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-meshes-tab.md#w31aac11b9c11c11c13)
+ [Level of Detail modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-meshes-tab.md#w31aac11b9c11c11c15)
+ [Material modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-meshes-tab.md#w31aac11b9c11c11c17)
+ [Mesh (Advanced) modifier](mesh-advanced-modifier.md)
+ [Origin modifier](mesh-advanced-modifier.md)
+ [Touch Bending modifier](mesh-advanced-modifier.md)
+ [CryPhysics Proxy modifier](mesh-advanced-modifier.md)

### Meshes tab properties

![The FBX Settings Meshes tab.]

****Add another mesh****
Creates a new mesh group for processing. A group may hold a single mesh or several meshes drawn from the `.fbx` file, and each group emits one `.cgf` file.

****Name mesh****
Type the label for the mesh group here. The value you supply becomes the name of the `.cgf` file holding the processed meshes, which then shows up beneath the `.fbx` file in the **Asset Browser**.

****Select meshes****
Pick which meshes from the `.fbx` file belong to this **mesh group**. Click the **Hierarchy** icon to reveal every mesh discovered in the `.fbx`, then tick the ones you want folded into the group and rendered as visible geometry. Any meshes meant to serve as PhysX collider assets should be left unchecked here so they're kept out of the **Mesh group**.

****Add Modifier****
Modifiers expose extra, specialized processing controls. Click the **Add Modifier** button to bring up the modifiers you can choose from:
+ **Cloth**
+ **Comment**
+ **CryPhysics Proxy**
+ **Level of Detail**
+ **Material**
+ **Mesh (Advanced)**
+ **Origin**
+ **Touch Bending**
A modifier stays hidden until the gem supplying it has been turned on in your project.
