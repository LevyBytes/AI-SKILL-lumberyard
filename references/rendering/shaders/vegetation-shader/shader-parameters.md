# Vegetation Shader

<a id="source-vegetation-shader-watervolume-shader-creating-static-skyboxes-adding-waterfalls-"></a> <a id="source-overview"></a> <a id="source-vegetation-shader"></a> <a id="source-vegetation-shader-1"></a> <a id="source-shader-parameters"></a>

Use the Vegetation shader to draw trees, bushes, grass, and similar foliage, and to drive assorted bending-motion effects on them.

For the best look and performance from this shader, follow these guidelines:
+ Set **AlphaTest** to `50` for opacity.
+ Set the **Diffuse** color to `128,128,128` for lighting.

### Shader Parameters

**Bending branch amplitude**
Drives the motion of the blue color within the complex bending setup.
Default value: `-0.5`

**Bending edges amplitude**
Drives the motion of the red color within the complex bending setup.
Default value: `0.2`

**Blend Factor**
Adjusts how visible the blending layer is. You must first enable the **Blendlayer** generation parameter.
Default value: `0`

**Blend Falloff**
Adjusts the blend falloff.
Default value: `1`

**Blend Layer 2 Spec**
Adjusts the specular intensity of the second blend layer. You must first enable the **Blendlayer** generation parameter.
Default value:

**Blend Layer 2 Tiling**
Adjusts the tiling of the second blend layer. You must first enable the **Blendlayer** generation parameter.
Default value:

**Blend Mask Tiling**
Adjusts the tiling of the blend mask.
Default value: `1`

**Cap opacity fall off**
Manages how alpha test textures fade when viewed at a sharp angle (so they read less like a flat plane). At `1` it's off; at `0` it's fully on.
Default value: `1`

**Detail bending frequency**
Sets the bending speed for the complex (wind) bending. Keep this value properly proportioned to the wind in your level.
Default value: `1`

**Indirect bounce color**
Sets how much color is bounced indirectly.
Default value: `136`, `136`, `136`

**Terrain Color Blend**
Governs how much terrain color mixes into the diffuse color up close. **Use Terrain Color** must be enabled for the chosen vegetation object first, unless **AutoMerge** is on.
Default value: `0`

**Terrain Color Blend Dist**
Governs how much terrain color mixes into the diffuse color at distance. **Use Terrain Color** must be enabled for the chosen vegetation object first, unless **AutoMerge** is on.
Default value: `0.5`

**Transmittance Color**
Tints the translucency. You must first enable the **Leaves** or **Grass** shader generation parameter.
Default value: `255`, `255`, `203`
