# Render to Texture

<a id="source-ebus-notification-bus-interface"></a> <a id="source-known-limitations"></a> <a id="source-prevent-graphical-artifacts-when-render-to-texture-is-active-with-the-following-cvars"></a> <a id="source-unsupported-features-in-the-render-target"></a>

The event bus (EBus) interface lets this component talk to other components across your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| `OnPreRenderToTexture` | Fires just before texture rendering starts for each **Render to Texture** component. | None | None | Yes |
| `OnPostRenderToTexture` | Fires once texture rendering completes for each **Render to Texture** component. | None | None | Yes |

### Known Limitations

On Windows, the **Render to Texture** component runs on DirectX 11.

### Prevent Graphical Artifacts When Render to Texture is Active with the Following CVARs

Pushes the object LOD update to the start of the frame rather than letting it happen at the tail of the prior frame. Skip setting this console variable and LOD flickering can show up.

For more information about setting console variables, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

```
e_LodForceUpdate=1
```

Switches off streaming-system precaching, which helps because the camera tends to jump a long way while render to texture is running.

```
e_AutoPrecacheCameraJumpDist=0
```

Switches on subpixel morphological antialiasing (SMAA) in place of temporal antialiasing (TAA).

```
r_AntialiasingMode=2
```

Switches off volumetric fog.

```
e_volumetricFog=0
```

Switches off multi-GPU mode.

```
r_MultiGPU=0
```

Switches off sparse voxel octree global illumination (the SVOGI gem).

```
e_GI=0
```

While the **Render to Texture** component is active, flickering or black or blurry textures can appear if the streaming system starts thrashing. Scenes that consume a lot of texture memory are especially prone to this.

The remedy is to raise `r_TexturesStreamPoolSize`, or to set **Max FPS** to `0` so the component refreshes every frame. Either change can give the streaming system room to prioritize textures.

**Tip**
To check whether streaming thrash is behind the artifacts, set `r_TexturesStreamingDebug` to `2`. That console variable lists the textures being streamed in along with their memory consumption.

### Unsupported Features in the Render Target

Because they don't function with more than one camera, the **Render to Texture** component does not support the features below.
+ TAA and SMAA
+ Lens flares
+ Sun shafts
+ Volumetric fog
+ CBuffer (constant buffer) occlusion (vis areas are supported)
+ Motion blur
+ Merged mesh vegetation
+ Shadows cache


Prerequisites: [owning Render to Texture context](adding-the-render-to-texture-component-in-a-scene.md).
