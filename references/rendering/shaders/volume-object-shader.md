# VolumeObject Shader: VolumeObject Shader, Shader Parameters, Shader Generation Parameters

<a id="source-volumeobject-shader"></a> <a id="source-volumeobject-shader-1"></a> <a id="source-shader-parameters-5"></a> <a id="source-shader-generation-parameters-4"></a>

Lumberyard's VolumeObject shader draws volumetric clouds complete with believable shading and self-shadowing.

Beyond its own shader parameters, the **Time of Day Editor**'s [**Cloud Shading** parameters](../../environment/sky-and-weather/time-of-day-parameters/volumetric-fog-parameters.md) can also influence how VolumeObject renders. Turn that off by clearing **Use TOD Settings** within the [Shader Generation Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-volumeobject.md#shader-ref-volumeobject-shader-generation-parameters).

### Shader Parameters

Global Density
Sets how thick the clouds look.
Default value: `1`

### Shader Generation Parameters

**Soft Intersections**
Improves transparency against opaque scene geometry. Apply this one sparingly, since it raises pixel shading cost.

**Back Lighting**
Turns on back lighting for volume objects, so the silhouette glows faintly when seen against the sun.

**Jittering**
Turns on jittering for volume objects.

**Soft Jittering**
Softens how the jittering reads on volume objects.

**Use TOD Settings**
Turns on time of day (TOD) settings.
