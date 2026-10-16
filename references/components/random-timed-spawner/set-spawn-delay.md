# Random Timed Spawner: SetSpawnDelay, GetSpawnDelay, SetSpawnDelayVariation, GetSpawnDelayVariation, Notification Bus Example Script

<a id="source-setspawndelay"></a> <a id="source-getspawndelay"></a> <a id="source-setspawndelayvariation"></a> <a id="source-getspawndelayvariation"></a> <a id="source-notification-bus-example-script"></a>

Sets the gap between entity spawns, in seconds.

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetSpawnDelay

Gives back the gap between entity spawns, in seconds.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### SetSpawnDelayVariation

Sets the random swing in spawn delay, in seconds.

The **Random Timed Spawner** component takes that value and computes a random amount it adds onto the **Spawn Delay** parameter.

For instance, a **SpawnDelayVariation** of `1.0` paired with a **Spawn Delay** of `2.0` puts the spawn-time range at (`2.0` +/– `1.0`), or between `1.0` and `3.0` seconds.

For more information, see [Timing](properties.md).

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetSpawnDelayVariation

Gives back the random swing in spawn delay, in seconds.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### Notification Bus Example Script

```
function example:OnActivate()
    RandomTimedSpawnerComponentRequestBus.Event.SetSpawnDelay(self.entityId, 0.5)
    RandomTimedSpawnerComponentRequestBus.Event.SetSpawnDelayVariation(self.entityId, 0.03)
end
```


Prerequisites: [owning section or bus context](properties.md).
