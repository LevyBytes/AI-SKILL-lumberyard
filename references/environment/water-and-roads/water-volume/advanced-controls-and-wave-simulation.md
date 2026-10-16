# Water Volume: Water Volume advanced controls and wave simulation, EBus Request Bus Interface

<a id="source-ebus-request-bus-interface"></a>

**Spillable Volume**
Sets how much volume is allowed to spill into a container underneath.
Default: `0.0`
Range: `0.0` to `∞`

**Volume Accuracy**
Sets how precise the surface level of the spilled volume is.
Default: `0.001`
Range: `0.0` to `∞`

**Extrude Border**
Sets the amount of border to add onto the spilled volume.
Default: `0.0`
Range: `0.0` to `∞`

**Convex Border**
Sets whether the container's convex hull is taken into account.
Default: false

**Object Size Limit**
Sets the smallest volume an object needs to affect the water surface.
Default: `0.001`
Range: `0.0` to `∞`Wave Simulation

**Surface Cell Size**
Sets the dimensions of the wave simulation cells.
Default: `0.0`
Range: `0.0` to `∞`

**Speed**
Sets how quickly each wave travels.
Default: `100.0`
Range: `0.0` to `∞`

**Dampening**
Sets how much dampening force the simulation applies.
Default: `0.2`
Range: `0.0` to `∞`

**Timestep**
Sets how often wave simulation ticks occur.
Default: `0.02`
Range: `0.0` to `∞`

**Sleep Threshold**
Sets the slowest velocity at which a cell comes to rest.
Default: `0.01`
Range: `0.0` to `∞`

**Depth Cell Size**
Sets the dimensions of the depth cell.
Default: `8.0`
Range: `0.0` to `∞`

**Height Limit**
Sets the maximum and minimum heights the surface may be deformed to.
Default: `7.0`
Range: `0.0` to `∞`

**Force**
Sets how strong the wave force is.
Default: `10.0`
Range: `0.0` to `∞`

**Simulation Area Growth**
Adds extra space when the water simulation grows beyond its bounds.
Default: `0.0f`
Range: `0.0` to `∞`

### EBus Request Bus Interface

The request functions below, used through the EBus interface, let you communicate with other components in your game. This EBus talks to an entity that has a **Water Volume** component attached. It's reachable both at game time and while editing, from C++, Lua, and the **Script Canvas** editor.

For more on using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).


Prerequisites: [owning Water Volume context](overview.md).
