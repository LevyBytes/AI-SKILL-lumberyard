# Mesh

<a id="source-mesh-ui-canvas-on-mesh-vegetation-layer-spawner-video-playback-bink"></a> <a id="source-overview"></a> <a id="source-mesh"></a> <a id="source-mesh-1"></a> <a id="source-mesh-component-properties"></a> <a id="source-advanced"></a> <a id="source-advanced-properties-for-dynamic-meshes"></a> <a id="source-advanced-properties-for-static-meshes"></a>

Attaching the **Mesh** component to an entity is how you give that entity visible geometry. The component exposes the central controls and options behind Lumberyard's core rendering features. Meshes (`.cgf`) are the geometry type it supports.

### Mesh Component Properties

Illustration: Mesh component properties in Lumberyard Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)).

These are the properties of the **Mesh** component:

****

| Property | Description |
| --- | --- |
| Visible | The entity shows up. |
| Mesh asset | Points to the asset file for the mesh entity. |
| Material override | Points to a material that overrides the default. |
| Opacity | How transparent the entity is. |
| Max view distance | The farthest distance from which this entity stays visible. |
| View distance multiplier | Tunes the maximum view distance. At `1.0`, the default maximum view distance applies. As an example, `1.1` stretches the default by 10%. |
| LOD distance ratio | Sets how the level of detail (LOD) ratio changes with distance. |
| Cast shadows | Throws shadow maps. |
| Use VisAreas | Lets vis areas govern the component's visibility. |

### Advanced

Which advanced properties the **Mesh** component exposes depends on whether the mesh is static or dynamic.
+ A mesh counts as dynamic when the **Static** property on the **Transform** component is left unset — the default state for a new entity. Dynamic meshes have no effect on nav meshes.
+ A mesh counts as static when the **Static** property on the **Transform** component is set. Static objects help with more optimal paths while rendering and processing, so creating static meshes wherever you can is recommended. A static mesh only moves or deforms when its **Receive Wind** or **Deformable Mesh** properties are set.

For further detail, see [Transform Component Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md#component-transform-properties).

#### Advanced Properties for Dynamic Meshes

When your mesh is dynamic, the **Mesh** component carries the advanced properties below.

Illustration: Advanced Mesh component properties for a dynamic mesh in Lumberyard Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)).

****

| Property | Description |
| --- | --- |
| Receive wind | Responds to wind. |
| Accept decals | Takes on decals. |
| Deformable mesh | Permits static mesh assets carrying particular dynamic data to deform. For instance, you might have a deforming mesh asset that stays in place. |

#### Advanced Properties for Static Meshes

When the mesh is static, the **Mesh** component carries the advanced properties below.

Illustration: Advanced Mesh component properties for a static mesh in Lumberyard Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)).

****

| Property | Description |
| --- | --- |
| Rain occluder | Halts or blocks dynamic raindrops. |
| Affect dynamic water | Stirs up ripples in dynamic water. |
| Receive wind | Responds to wind. |
| Accept decals | Takes on decals. |
| Affect navmesh | Influences navmesh generation. |
| Visibility occluder | Blocks other objects from view. |
| Deformable mesh | Permits static mesh assets carrying particular dynamic data to deform. For instance, you might have a deforming mesh asset that stays in place. |
| Affects GI | Influences global illumination results. |

**Note**
Turn on the **Receive wind** or **Deformable mesh** settings and the entity's **Transform** component stays **Static**, yet the mesh itself is treated as dynamic.
