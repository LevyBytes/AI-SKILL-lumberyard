# Environment Probe: Options, Animation, Cubemap Generation, Additional Resources, EBus Request Bus Interface

<a id="source-options"></a> <a id="source-animation"></a> <a id="source-cubemap-generation"></a> <a id="source-additional-resources"></a> <a id="source-ebus-request-bus-interface"></a>

These are the options:

**View distance multiplier**
Tunes the farthest view distance. As an example, **1.0** keeps the default and **1.1** reaches 10% beyond the default.

**Minimum spec**
The lowest specification setting at which this light turns on.

**Voxel GI mode**
How the light interacts with voxel global illumination (GI).

**Use VisArea**
The light responds to visible areas.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only the immediate area.

**Volumetric fog only**
The light reaches volumetric fog only.

**Volumetric fog**
The light reaches volumetric fog along with the surrounding area.

### Animation

These are the animation settings:

**Style**
Type a number to pick a preset light animation curve to play, as defined within the `Light.cfx` file. Allowed values run from **0** to **48**. The **40** to **48** range is also available for testing and debugging.

**Speed**
A multiple of the base animation rate. As an example, a value of **2.0** runs an animation at double speed.

**Phase**
The animation's starting offset, ranging from **0** to **1**. A value of **0.1** lands 10% into the animation. You might use this, for instance, to keep lights that share a scene and an animation from animating in lockstep.

### Cubemap Generation

These are the cubemap generation settings:

**Cubemap**
Choose **Generate** to build or rebuild a cubemap for this probe. This button stays active only while **Use customized cubemap** is cleared.
Choose **Reset** to reset a cubemap for this probe.

**View cubemap**
Shows a preview of the cubemap inside the viewport. This option is available only once a cubemap exists.

**Use customized cubemap**
When selected, you can point **Cubemap asset** at a custom cubemap. When cleared, a cubemap gets generated.

**Cubemap asset **
File path for the cubemap asset.

### Additional Resources

To learn more about the **Environment Probe** component, see the following:
+ [Intro to Environment Lighting]
+ [Getting Started: Using Lighting Tutorial (video)]

### EBus Request Bus Interface

Reach for the request functions below on the EBus interface to talk to the other components in your game.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

Common EBus functions are shared across all light components. For details, see [Light Components EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-area-light.md#component-light-ebusrequest).

Prerequisites: [owning Environment Probe context](general-settings.md).
