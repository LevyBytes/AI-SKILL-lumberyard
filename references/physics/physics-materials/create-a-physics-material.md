# Physics materials

<a id="source-create-a-physics-material"></a> <a id="source-assign-a-physics-material-library"></a> <a id="source-assign-a-physics-material"></a> <a id="source-assign-physics-materials-per-face"></a> <a id="source-terrain-physics-materials"></a>

A physics material sets the physical traits of a PhysX collider. Making one begins with building a physics material library.

**To create a physics material**

1. From the **Tools** menu, open Asset Editor.

1. Within the Asset Editor, pick **New**, **Physics Material** under the **File** menu to start a new physics material library.
Illustration: Create a physics material library in the Asset Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).

1. Click the **+** on the right to drop a new physics material into the library.
Illustration: Create a physics material library in the Asset Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).

1. Give the physics material a name through the **Surface Type** property, then set its properties however you like.
**Note**
Repeating the previous two steps lets you put more physics materials into the library.

1. Pick **Save As** from the Asset Editor's **File** menu to store both the library and the physics material.

### Assign a physics material library

You can apply physics materials to a whole PhysX collider, or per face when the PhysX mesh is a triangle mesh. Either way, you start by assigning the library that holds the material you want.

**To assign a physics material library**

1. A default physics material library ships with your project. Whenever a new PhysX collider component is added to an entity, that default library is what gets assigned. Swap the default out by choosing **PhysX Configuration** from the **Tools** menu, then, on the **Global Configuration** tab, clicking the **...** button beside **Default Physics Material Library** to choose a different default.
Illustration: PhysX Configuration, default physics material library. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).
**Note**
The default physics material library can't be deleted. Should it be removed or become invalid, opening the editor automatically generates a fresh library called `SurfaceTypeMaterialLibrary`.

1. Fresh **PhysX Collider** components come with the default physics material library already assigned, shown in gray text within the component properties. Change a collider's assigned library by clicking the **...** button beside **Physics Material - Library** in the **PhysX Collider** component properties. Click the **x** button beside **Physics Material - Library** there to revert to the default physics material library.
Illustration: PhysX Collider, setting the physics material library. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).
**Note**
This same approach sets the physics material library on any component carrying a **Physics Material - Library** property, such as **PhysX Collider**, **PhysX Ragdoll**, **PhysX Character Controller**, and **Terrain Texture Layers**.

### Assign a physics material

With the **Physics Asset** shape chosen and **Physics Materials from Mesh** turned on, this collider's physics material is set automatically from the surface type in the mesh's material. To set it by hand, clear the **Physics Materials from Mesh** property, then apply a material by picking one in the **Mesh Surfaces - Entire object** property list.

Illustration: PhysX Collider, setting the physics material. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).

**Warning**
A known issue exists where swapping physics material libraries across colliders such as **Ragdoll PhysX** components fails to refresh the physics material list to the newly assigned library. Force the list to refresh by clicking another collider and then returning to the original one.

### Assign physics materials per face

Static entities holding PhysX collider triangle mesh assets support per-face physics material assignment. You lay out where materials go by tagging the faces of the triangle collision mesh with placeholder materials inside a content creation application. Each placeholder material's name turns into a physics material property on the collider component.

For more information on creating PhysX collider mesh assets, see [FBX Settings PhysX export](../../assets/fbx/fbx-settings-phys-x-export.md).

**Note**
Placeholder material names can drive automatic material assignment in Lumberyard if you include an `_` in the name. On PhysX collider mesh assets, the FBX exporter reads placeholder material names as `PropertyName_PhysicsMaterialName`.
A placeholder named `Road` produces a physics material property called **Road** under **Mesh Surfaces** on the collider component.
A placeholder named `Road_Dirt` produces a **Road** property and tries to set the physics material named **Dirt** on it, provided the assigned physics material library holds a material named **Dirt**.

In the case below, the PhysX collider mesh asset carries two placeholder materials, *Mud* and *Grass*. The FBX exporter turns those placeholder names into physics material properties, and matching physics materials get pulled from the physics material library.

Illustration: PhysX Collider, per face physics materials. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).

### **Terrain physics materials**

The default physics material is what terrain receives. Assign materials to the various surface types through the **[Terrain Texture Layers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-texture-layers-intro.md)** editor.

Illustration: Surface ID and Material Library properties in the Terrain Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).

**Note**
Adding terrain physics materials requires a **[PhysX Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-terrain.md)** component in your scene.
Changing the layer's material is what makes the engine produce a unique surface ID that the physics material can attach to. Layers that share one surface ID have to carry the same physics material.


Prerequisites: [owning Physics materials context](physics-material-properties.md).
