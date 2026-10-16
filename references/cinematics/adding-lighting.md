# Adding Lighting

<a id="source-adding-lighting-moving-an-entity-in-a-scene-animating-characters-in-scenes-animating-depth-of-field-"></a> <a id="source-overview"></a> <a id="source-adding-lighting"></a> <a id="source-adding-lighting-1"></a> <a id="source-cinematic-lighting-best-practices"></a> <a id="source-light-components-and-exposed-tracks"></a>

A sequence can run its own lighting setup, built from light components and/or time-of-day settings that fire only while the sequence plays. Drop the light components into the sequence, then add whichever tracks you mean to animate. To dial in the time of day, point the [Console Variable Node](console-variable-node.md) at those settings.

##

### Cinematic Lighting Best Practices

Below are the suggested guidelines and best practices for lighting in cinematics.
+ Switch lights on and off from within the Track View. Leaving lights off by default keeps them from rendering by accident in game or disrupting a scene shot. Animate each light's **Visible** track to control when it comes on or goes dark.
+ Turn off gameplay and cubemap lights for individual shots where they would otherwise interfere.
+ On pre-rendered cinematic scenes, drive the right time of day with the console variable `e_timeofday`.

For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).
+ On real-time cinematics, fire the correct time of day from a track event node instead. For more information, see [Event Node](event-node.md).
+ On pre-rendered cinematic scenes, switch on high quality shadows mode through the [Shadows Setup Node](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-track-view-nodes-shadows.md).
+ On pre-rendered cinematic scenes, performance is a non-issue, so leave shadow casting on at all times and add as many spotlights as the shot calls for. Lean on projector textures for spotlights wherever you can. Hold the **SpecularMultiplier** value at `1`.
+ Point lights produce far better shadowmaps when the **ProjectorFOV** value sits as low as it can. Nudging the **ProjectorFOV** value up a bit softens the shadows, at the cost of some shadowmap accuracy.
+ Skip ambient lights, since they flatten contrast and light up places you didn't intend. Instead, drive the darkest shadow as deep as possible with cubemaps, then layer in lights to lift the overall illumination.

### Light Components and Exposed Tracks

The light components below, along with their properties, can be added as animatable tracks within a sequence.

**[Area Light](../rendering/lighting-and-shadows/area-light/general-settings.md) component**
+ **Ambient**
+ **Area FOV**
+ **Area Height**
+ **Area Max Distance**
+ **Area Width**
+ **Color**
+ **Diffuse Multiplier**
+ **Specular Multiplier**
+ **Visible**

**[Environment Probe](../rendering/lighting-and-shadows/environment-probe/general-settings.md) component**
+ **Color**
+ **Diffuse Multiplier**
+ **Probe Area Dimensions**
+ **Probe Attenuation Fallout**
+ **Probe Box Height**
+ **Probe Box Length**
+ **Probe Box Projected**
+ **Probe Box Width**
+ **Probe Fade**
+ **Probe Sort Priority**
+ **Specular Multiplier**
+ **Visible**

**[Point Light](../rendering/lighting-and-shadows/point-light/general-settings.md) component**
+ **Ambient**
+ **Color**
+ **Diffuse Multiplier**
+ **Point Attenuation Bulb Size**
+ **Point Max Distance**
+ **Specular Multiplier**
+ **Visible**

**[Projector Light](../rendering/lighting-and-shadows/projector-light/general-settings.md) component**
+ **Ambient**
+ **Color**
+ **Diffuse Multiplier**
+ **Projector Attenuation Bulb Size**
+ **Projector FOV**
+ **Projector Max Distance**
+ **Projector Near Plane**
+ **Specular Multiplier**
+ **Visible**
