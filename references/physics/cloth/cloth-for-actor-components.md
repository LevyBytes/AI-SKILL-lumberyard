# Cloth for Actor components: Cloth for Actor components, Add Cloth to Actor components, Add cloth colliders to an actor, View the Cloth Simulation

<a id="source-cloth-for-actor-components"></a> <a id="source-cloth-for-actor-components-1"></a> <a id="source-add-cloth-to-actor-components"></a> <a id="source-add-cloth-colliders-to-an-actor"></a> <a id="source-view-the-cloth-simulation"></a>

This feature is in preview release and is subject to change.

**Cloth** depends on the **NVIDIA Cloth** gem being enabled. For more information, see the [NVIDIA Cloth gem](nvidia-cloth-gem.md) documentation.

Cloth assets for **Actor**-component entities can be authored in whatever content creation tool you prefer and brought into Lumberyard through an `.fbx` file. Such an actor asset is expected to include:

**Actor mesh**
One or more skeleton-skinned meshes that visually represent the actor and are **not** themselves simulated as cloth.

**Cloth mesh**
One or more meshes that do get simulated and rendered as cloth.
+ The cloth mesh has to be skinned to bones, though those bones can be shared rather than dedicated to the cloth mesh. They do need to belong to the actor's skeletal hierarchy. Since the simulation drives this mesh, keeping the number of extra bones small is recommended.
+ Per-vertex mass and constraint data can be painted onto the cloth using your content tool's vertex color feature. For more information see [Per vertex properties for cloth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-vertex-data.md).

**Skeleton**
A skeleton that drives both the actor and cloth meshes. The cloth meshes can be skinned to dedicated bones or any bones in the hierarchy, but those driving bones must live within the skeleton's hierarchy.

**Animation**
A **Motion set** plus an **Anim graph** built on the actor's skeleton. With **Motion constraints**, keyframed cloth animation can be blended together with simulated cloth.

**Note**
Sample **Actor** component cloth assets ship inside the **NVIDIA Cloth** gem directory, at `/dev/Gems/NvCloth/Assets/Objects/cloth/Chicken/`.

For imformation on exporting actor assets, see [FBX Settings actor export](../../assets/fbx/fbx-settings-actor-export.md)

### Add Cloth to Actor components

You make cloth by attaching a **Cloth** component to an entity that already carries an **Actor** component, then tuning that **Cloth** component's properties.

1. Within Lumberyard Editor, drop a new entity into the level.

1. Attach an **Actor** component to the entity and point it at the actor asset and material.

1. Attach an **Anim Graph** component and point it at the actor anim graph asset and motion set.

1. Attach a **Cloth** component to the entity.

1. Configure the cloth data on the actor asset.

1. Use the button next to the **Mesh node** property to bring up the **FBX Settings** window.
Illustration: Amazon Lumberyard cloth component mesh node select. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-actors.md)).

1. In the **FBX Settings** window, go to the **Actors** tab and pick **Add Modifier**, **Cloth**.

1. Within the **Cloth** modifier area:

1. Pick the cloth mesh from the drop-down list.

1. Where it applies, pick the vertex color stream and channel holding the **Inverse Masses** data. Absent that data, every vertex falls back to an inverse mass of 1.0.

1. Where it applies, pick the vertex color stream and channel holding the **Motion Constraints** data. Absent that data, every vertex falls back to a motion constraint of 1.0.

1. Where it applies, pick the vertex color streams and channels holding the **Backstop Offset** and **Backstop Radius** data. Absent that data, the simulation applies no backstop constraints at all.
Illustration: Amazon Lumberyard cloth modifier setup. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-actors.md)).

1. Pick the **Update** button. **Asset Processor** then reprocesses the asset so it carries the cloth data.

1. Set up the cloth component.

1. From the drop-down list, choose the cloth mesh node.
Illustration: Amazon Lumberyard cloth component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-actors.md)).

1. Tune the cloth properties until the cloth behaves the way you want. For more information, see [Cloth Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-cloth.md).

1. The **Motion constraints** properties **Max Distance** and **Scale** let you blend between simulated cloth and keyframe animation.

### Add cloth colliders to an actor

Attaching cloth colliders to an actor keeps the cloth from passing through the actor's mesh while it simulates. You add these colliders to actors inside **Animation Editor**. For information on adding cloth colliders to an actor, see [Add Cloth Colliders to actors](add-cloth-colliders-to-actors.md).

### View the Cloth Simulation

Within Lumberyard Editor, hit Ctrl+G or click the **Play** button to launch your project.

Illustration: Amazon Lumberyard cloth simulation with the NVIDIA Cloth gem. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth-actors.md)).
