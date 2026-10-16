# Point Light: Shadow Settings, Animation, EBus Request Bus Interface

<a id="source-shadow-settings"></a> <a id="source-animation"></a> <a id="source-ebus-request-bus-interface"></a>

Here are the shadow settings:

**Terrain Shadows**
Counts the terrain among this light's shadow casters.

### Animation

Here are the animation settings:

**Style**
Type a number to choose a preset light animation curve defined in the `Light.cfx` file, to be played. Valid values are **0** to **48**. Values **40** to **48** are also available for testing and debugging.
Default value: 0

**Speed**
A multiple of the base animation rate. For instance, **2.0** runs an animation at double speed.
Default value: 1

**Phase**
The animation's start offset, from **0** to **1**. **0.1** lands 10% into the animation. You might use this, for example, to keep lights that share a scene and animation from playing in lockstep.
Default value: 0

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the EBus interface.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

Every light component shares a common set of EBus functions. For more information, see [Light Components EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-area-light.md#component-light-ebusrequest).


Prerequisites: [owning Point Light context](general-settings.md).
