# Using Actor LODs to Optimize Game Performance

<a id="source-using-actor-lods-to-optimize-game-performance"></a> <a id="source-using-actor-lods-to-optimize-game-performance-1"></a> <a id="source-using-actor-lods-in-lumberyard"></a> <a id="source-features"></a> <a id="source-requirements-and-limitations"></a> <a id="source-using-digital-content-creation-tools-to-create-lods"></a> <a id="source-using-the-fbx-settings-tool-to-check-lods"></a>

Levels of detail (LODs) give you a way to tune how efficiently a game renders. The payoff is largest in big in-game worlds, where hardware, frame rate, and real-time rendering ceilings all impose hard limits. By showing progressively coarser geometry on objects that sit farther from the camera, LODs cut draw calls and lift performance. Lower LODs cut draw calls even further by collapsing several textures down into a single one.

**Topics**
+ [Using Actor LODs in Lumberyard](using-actor-lods-in-lumberyard.md)
+ [Using Digital Content Creation Tools to Create LODs](using-actor-lods-in-lumberyard.md)
+ [Using the FBX Settings Tool to Check LODs](using-actor-lods-in-lumberyard.md)
+ [Adding Actor LOD to a Level in Lumberyard](adding-actor-lod-to-a-level-in-lumberyard.md)
+ [Adding the Simple LOD Distance Component](adding-actor-lod-to-a-level-in-lumberyard.md)

### Using Actor LODs in Lumberyard

Beyond an actor's base mesh, Lumberyard lets you attach as many as five actor LODs. The most detailed level is an LOD of `1`, while an LOD of `5` carries the least. From one level to the next, vertex counts usually drop by about half and the material count shrinks as well.

### Features

Skinned meshes, skeletons, and materials or textures can all carry actor LODs in Lumberyard. The engine handles the following:
+ Supplies a **Simple LOD Distance** component for rendering the various LODs.
+ Pulls skinned mesh LODs in from one FBX file and imports them.
+ Fills in skinned mesh LODs automatically when they follow a soft naming convention.

### Requirements and Limitations

Keep these requirements in mind:

**Skinned Meshes**
+ Every LOD mesh has to skin to the same skeleton, though the choice of which bones to skin to is yours.

**Skeletons**
+ Build a separate skeletal hierarchy if you want each LOD mesh skinned to its own skeleton.
+ Across every LOD, the skeleton hierarchy has to stay identical. Strip leaf bones first, then work your way up the chain.
+ Bones in the middle can't be removed at lower LODs. As an example, with `Spine1`, `Spine2` and `Spine3` at an `LOD` of `1`, deleting `Spine2` while keeping `Spine1` and `Spine3` isn't allowed.

**Materials or Textures**
+ A separate material group is needed for each actor.
+ Author a material LOD using the same process you'd follow for any static-mesh material.

### Using Digital Content Creation Tools to Create LODs

When you author actor LODs inside a DCC tool such as Autodesk Maya or Autodesk 3ds Max, either of these two approaches works:
+ Soft naming conventions
+ LOD groups
**Important**
At present, only skeletons built with LOD groups are supported by Lumberyard.

**To use the soft naming convention to create LODs**

1. Build an actor that has several LOD meshes, tagging each LOD mesh's name with a suffix at its end. Examples appear in the table below.

   | Suffix | Example mesh name |
   | --- | --- |
   | `_lod0` | `Rin_lod0` |
   | `_lod1` | `Rin_lod1` |
   | `_lod2` | `Rin_lod2` |
   | `_lod3` | `Rin_lod3` |
   | `_lod4` | `Rin_lod4` |
   | `_lod5` | `Rin_lod5` |

For more information, see [FBX soft naming conventions](../../assets/fbx/fbx-soft-naming-conventions/viewing-soft-naming-conventions.md).

1. Export the meshes to FBX format so they're usable in Lumberyard by following the steps in [Customize FBX asset export with FBX Settings](../../assets/fbx/customize-fbx-asset-export-with-fbx-settings.md).

**To use LOD groups to create actor LODs**
+ Build an actor with several LOD meshes by parenting the skeleton and the LOD meshes under an empty LOD group. The example below is a skeleton built with an LOD group and brought into Lumberyard.
Illustration: Skeleton created as an LOD group ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/using-actor-LODs-optimize-game-performance.md)).

### Using the FBX Settings Tool to Check LODs

Once your `.fbx` file is exported to Lumberyard, proceed as follows:

**To use the FBX Settings to check LODs**

1. From Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. Give the `.fbx` file a right-click and pick **Edit Settings**. A **Level of Detail** modifier listing the extra LOD meshes appears in the **FBX Settings** tool.

Illustration: LOD entries in the FBX Settings tool ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/using-actor-LODs-optimize-game-performance.md)).

The **FBX Settings** tool lets you confirm that your LODs came in correctly. For now you can also deselect a mesh or skeleton on a per-LOD basis, but moving a mesh or skeleton across a level, or adding a fresh one to a level, isn't possible.
