# Projector Light: Options, Shadow Settings, Animation, Additional Resources, EBus Request Bus Interface

<a id="source-options-1"></a> <a id="source-shadow-settings-1"></a> <a id="source-animation-1"></a> <a id="source-additional-resources"></a> <a id="source-ebus-request-bus-interface-1"></a>

Here are the options:

**View distance multiplier**
Tunes the maximum view distance. For instance, **1.0** keeps the default and **1.1** reaches 10% beyond it.
Default value: 1

**Minimum spec**
The lowest specification value at which this light turns on.
Default value: Low

**Cast shadow spec**
The lowest specification at which shadows are cast.
Default value: Never

**Voxel GI mode**
How the light works with voxel global illumination (GI). Choose **None**, **Static**, or **Dynamic**.

**Use VisAreas**
Visible areas affect the light. Leave it off and the light pays no attention to visible areas.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only its immediate area.

**Volumetric fog only**
The light touches volumetric fog only.

**Volumetric fog**
The light touches volumetric fog plus the area around it.

### Shadow Settings

Here are the shadow settings:

**Terrain Shadows**
Counts the terrain among this light's shadow casters.

### Animation

Here are the animation settings:

**Style**
Type a number to choose a preset light animation curve defined in the `Light.cfx` file, to be played. Valid values are **0** to **48**. Values **40** to **48** are also available for testing and debugging.
Default value: 0

**Speed**
A multiple of the base animation rate. For instance, **2.0** makes an animation play at double speed.
Default value: 1

**Phase**
The animation's start offset, from **0** to **1**. **0.1** lands 10% into the animation.
You might use this, for example, to keep lights that share a scene and animation from playing in lockstep.
Default value: 0

### Additional Resources
+ For more on the **Projector Light** component, see the following:
  + [Intro to Environment Lighting]
  + [Getting Started: Using Lighting Tutorial (video)]

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the EBus interface.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

Every light component shares a common set of EBus functions. For more information, see [Light Components EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-area-light.md#component-light-ebusrequest).


Prerequisites: [owning Projector Light context](general-settings.md).
