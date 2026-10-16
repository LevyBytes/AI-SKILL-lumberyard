# TemplBeamProc Shader: TemplBeamProc Shader, Best Practices, Shader Parameters, Shader Generation Parameters

<a id="source-templbeamproc-shader"></a> <a id="source-templbeamproc-shader-1"></a> <a id="source-best-practices"></a> <a id="source-shader-parameters-4"></a> <a id="source-shader-generation-parameters-4"></a>

Reach for the TemplBeamProc shader to produce low-cost, fog-style light-beam effects while still controlling the beam's size and how it blends.

### Best Practices

When working with this shader, keep the following recommendations in mind:
+ Enable the **No Shadow** property found under **Advanced**.
+ Dial **Opacity** up to 100%.
+ Drop a plain grayscale texture that has no alpha into the **Diffuse** texture map slot.
+ Because the shader fades out faces rendered at certain angles relative to the camera, assign separate sub-materials to the top plane and the crossing planes so you can govern the visibility angle.

### Shader Parameters

**ColorMultiplier**
Raises or lowers brightness along with blending.
Default value: 1

**EndColor**
Defines the gradient's ending color.
Default value: 255,255,255

**EndRadius**
Defines the effect's radius (in meters) where the object ends.
Default value: 2

**Length**
Tunes how the rendered effect is scaled.
Default value: 10

**OriginalLength**
Defines the length-scaling factor. When **Length** and **OriginalLength** match, the object sits at 100% scale.
Default value: 10

**OriginalWidth**
Defines the width-scaling factor. When **Width** and **OriginalWidth** match, the object sits at 100% scale.
Default value: 1

**Soft intersection factor**
Governs how softly the surface meets other opaque geometry in the scene.
Default value: 1

**StartColor**
Defines the gradient's starting color.
Default value: 255,255,255

**StartRadius**
Defines the effect's radius (in meters) where the object begins.
Default value: 1

**View dependency factor**
Governs how the effect fades in and out according to the facing angle toward the camera.
Larger values keep the effect visible longer even at nearly 90° to the camera; smaller values make it disappear sooner.
Default value: 2

### Shader Generation Parameters

**Noise map**
Turns on a 3D animated noise map that gives the beams pleasing motion. That motion, however, isn't adjustable through any parameter.

**Muzzleflash**
Turns on usage as a muzzle flash effect.
