# Random Timed Spawner: Random Timed Spawner, Random Timed Spawner Properties, Timing, EBus Request Bus Interface

<a id="source-random-timed-spawner"></a> <a id="source-random-timed-spawner-1"></a> <a id="source-random-timed-spawner-properties"></a> <a id="source-timing"></a> <a id="source-ebus-request-bus-interface"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Random Timed Spawner** component spawns a dynamic slice that you specify. It drops that slice on a set interval — with some random interval variation — at a random point inside a volume you define.

The **Random Timed Spawner** component needs these other components on the same entity:
+ **[Spawner](../spawner/component-properties.md)** component – Handles spawning the slice.
+ **[Box Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** or **[Cylinder Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)** component – Marks out the volume of spots where entities may spawn.

Together they let you shape the random distribution that picks the random points within the volume.

For now, these random distribution types govern how entities land in random positions:
+ Normal distribution
+ Uniform Real distribution

The **Random Timed Spawner** component ships with the LmbrCentral gem. For more information, see [Add modular features and assets with Gems](../../gems/add-modular-features-and-assets-with-gems.md).

**Example**
Here a **Random Timed Spawner** component is set to the Uniform Real distribution type.

**Contents**
+ [Random Timed Spawner Properties](properties.md)
  + [Timing](properties.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-random-timed-spawner.md#component-random-timed-spawner-ebus-request)
  + [Enable](enable.md)
  + [Disable](enable.md)
  + [Toggle](enable.md)
  + [IsEnabled](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-random-timed-spawner.md#random-timed-spawner-ebus-is-enabled)
  + [SetRandomDistribution](enable.md)
  + [GetRandomDistribution](enable.md)
  + [SetSpawnDelay](set-spawn-delay.md)
  + [GetSpawnDelay](set-spawn-delay.md)
  + [SetSpawnDelayVariation](set-spawn-delay.md)
  + [GetSpawnDelayVariation](set-spawn-delay.md)
  + [Notification Bus Example Script](set-spawn-delay.md)

### Random Timed Spawner Properties

**Enabled**
Lets slices spawn with the parameters you set.
Default value: `True`

**Random Distribution**
Picks the random distribution type the **Random Timed Spawner** component uses when building random spawn positions.
Default value: Uniform Real
Valid values: Normal, Uniform Real

### Timing

**Spawn Delay**
The gap between spawns, in seconds.
With the **Enabled** parameter at `true`, a value of `2.0` means a spawn fires every two seconds once the **Random Timed Spawner** component is active.
Default value: `5.0`
Valid values: -∞ to ∞

**Spawn Delay Variation**
How much random variation gets folded into the spawn delay.
For instance, a value of `1.0` paired with a **Spawn Delay** of `2.0` puts the spawn-time range at (`2.0` +/– `1.0`), or between `1.0` and `3.0` seconds.
Default value: `0`
Valid values: -∞ to ∞

### EBus Request Bus Interface

Use this EBus to reach an entity that carries a **Random Timed Spawner** component. It's available both at game run time and while editing, and you can get at it from C++, Lua, and the **Script Canvas** editor.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).
