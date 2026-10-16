# Multiple UV sets for meshes and actors

<a id="source-multiple-uv-sets-for-meshes-and-actors"></a> <a id="source-multiple-uv-sets-for-meshes-and-actors-1"></a> <a id="source-processing-multiple-uv-sets"></a> <a id="source-materials-and-multiple-uv-sets"></a> <a id="source-independent-tiling-and-uv-sets"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

**FBX Settings** can bring in more than one UV set. Having multiple UV sets lets you lay a detail or blend layer map onto your geometry using UV sets kept separate from the diffuse, normal, and spec UV sets. They also let you add an animated glow that stays independent of the other texture maps on a mesh.

(Figure: anim multi uv support)

**Topics**
+ [Processing multiple UV sets](multiple-uv-sets-for-meshes-and-actors.md)
+ [Materials and multiple UV sets](multiple-uv-sets-for-meshes-and-actors.md)
+ [Independent tiling and UV sets](multiple-uv-sets-for-meshes-and-actors.md)

### Processing multiple UV sets

Each mesh in Lumberyard can hold up to two UV sets. **Asset Processor** applies these rules when handling UV sets:
+ When the `.fbx` file holds one or two UV sets, both are exported automatically.
+ When the `.fbx` file holds three or more UV sets, only the first two are exported automatically and the rest are dropped.

### Materials and multiple UV sets

By default, **FBX Settings** builds materials for the mesh you export. To tell the material how to make use of the second UV set, turn to the **Shader Generation Parameters** in the **Material Editor**.

To apply the second UV set, work through these steps:

1. From Lumberyard Editor, pick **Tools** and then **Material Editor**.

1. Over in the left pane, browse to and select the material you want.

1. In the right pane, beneath **Shader Generation Params**, do the following to route the second UV set to one of these features:
   + Blend Layer – Tick **Blendlayer** and **Use UV set 2 for blendlayer maps** to send the second UV set to the **Second Diffuse Map**, **Specular**, **Height**, **Bump**, and **Blending Map** texture slots.
   + Detail Map – Tick **Detail mapping** and **Use UV set 2 for detail map** to send the second UV channel to the **Detail** texture slot.
   + Emittance Map – Tick **Use UV set 2 for emittance map** to send the second UV channel to the **Emittance** and **Decal** texture slots.

### Independent tiling and UV sets

On the **Second Diffuse Map**, the blend layer's texture inputs — tiling, rotation, and oscillation — can each take their own values. Adjusting them leaves the tiling, rotation, and oscillation on the first **Diffuse Map** alone, and those values also stay off the **Blend Map**. To tile the **Blend Map**, use the **Blend Mask Tiling** parameter found under **Shader Params**.

Independent tiling, rotation, and oscillation values are likewise available for the **Detail** and **Emittance** map features.

To give the texture inputs their own values, work through these steps:

1. From Lumberyard Editor, pick **Tools**, **Material Editor**.

1. Over in the left pane, browse to and select the material you want.

1. In the right pane, do the following:
   + Under **Texture Maps**, change the **Tiling**, **Rotator**, and **Oscillator** values for your diffuse maps.
   + Under **Shader Params**, change the **Blend Mask Tiling** parameter for your blend map.
