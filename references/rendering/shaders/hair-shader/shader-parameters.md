# Hair Shader: Hair Shader, Shader Parameters

<a id="source-hair-shader"></a> <a id="source-hair-shader-1"></a> <a id="source-shader-parameters-2"></a>

A dedicated shader for hair and fur, the Hair shader brings varied color, stranding, and animation effects. Hair is fairly tough to render in real time at high quality, owing to its very fine geometry and particular lighting behavior. Depending on the style, you may need a simple scalp plane or a more elaborate shape that captures the hairstyle's volume. Sometimes splitting a hairstyle into several large patches is the better call.

### Shader Parameters

**Alpha Blend Multiplier**
Multiplies the alpha map so that grayscale values rise. Handy for the **Thin Hair** shader generation parameter.
Default value: 1

**Diffuse Wrap**
Lets light filter through the hair, lighting up a broader area.
A tightly woven braid would carry a lower **Diffuse Wrap** value (the hair being very dense), while sparse, loose hair would carry a high **Diffuse Wrap** value.
Default value: 0.5

**Indirect bounce color**
Sets how much color bounces in indirectly.
Default value: 136,136,136

**Secondary Color**
Sets the color and intensity of the secondary specular highlight.
The diffuse color drives the primary highlight color, whereas the secondary highlight tends toward a more neutral color.
Default value: 217,217,217

**Secondary Shift**
Lets the secondary highlight slide across the hair mesh's surface. Be sure it harmonizes with the primary highlight, whose position can't be shifted.
Default value: 0.1

**Secondary Width**
Sets how wide the secondary specular highlight is.
Default value: 1.5

**Shift Variation**
Introduces variation into the shift of the secondary highlight.
Default value: 0

**Soft Intersection**
Governs how the hair alpha-blends against skin or scalp.
Default value: 0

**Strand Width**
Sets how wide the view-aligned hair strands are. A mesh exported from DCC tools for this feature comes out fairly thin. The value acts as a multiplier against the mesh's V coordinate (width) in UV space, which you can use to control strand thickness — for instance, thinner strands toward the border areas.
For this parameter to apply, the **View aligned strands** shader generation parameter must be enabled.
Default value: 0.01

**Thin Hair Threshold**
Sets how alpha blending behaves for screen-space effects like DOF and motion blur. Lower values make the blend harder but may bring artifacts. Higher values soften the blend, though in places the hair can turn into a blurry mess.
The fairly low default handles most gameplay fine, but cinematics may call for hand-tuning. The value then needs to be animated through the scene.
For this parameter to apply, the **Thin Hair** shader generation parameter must be enabled.
Default value: 0.05

**Wind frequency**
Sets how fast the vertices deform.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 0

**Wind phase**
Sets the hair animation phase and randomizes how it deforms.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 1

**Wind wave0 amp**
Sets the amount, or amplitude, by which the vertices deform.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 0

**Wind wave2 amp**
Sets the amount, or amplitude, by which the vertices deform along a different curve.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 0
