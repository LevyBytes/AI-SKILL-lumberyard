# Blast Family Mesh Data component

<a id="source-blast-family-mesh-data-component-decal-infinite-ocean-physx-collider"></a> <a id="source-overview"></a> <a id="source-blast-family-mesh-data-component"></a> <a id="source-blast-family-mesh-data-component-1"></a> <a id="source-blast-family-mesh-data-component-properties"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

The **Blast Family Mesh Data** component is where you assign the mesh and material assets for NVIDIA Blast entities. It pairs with the **Blast Family** component. This topic covers the **Blast Family Mesh Data** component's properties.

The [NVIDIA Blast gem](nvidia-blast-gem.md) supplies the **Blast Family Mesh Data** component.

For guidance on putting the **Blast Family Mesh Data** component to use, see [Simulated destruction with NVIDIA Blast](simulated-destruction-with-nvidia-blast.md).

### Blast Family Mesh Data component properties

**Show mesh assets**
When ticked, you can hand-add mesh assets to this **Blast Family Mesh Data** component.
Ticking **Show mesh assets** reveals the **Mesh assets** list. Click the **+** button to the right of **Mesh assets** to create a list entry. Click the **Folder** button to choose a mesh for that entry.

**Material**
The material providing the visual look of the meshes in this **Blast Family Mesh Data** component.

**Blast Slice**
A blast slice for this **Blast Family Mesh Data** component. Blast slices come out of processing blast assets with the Python asset builder for NVIDIA Blast. A blast slice automatically loads the mesh assets and material into the **Blast Family Mesh Data** component.
