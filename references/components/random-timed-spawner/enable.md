# Random Timed Spawner: Enable, Disable, Toggle, IsEnabled, SetRandomDistribution, GetRandomDistribution

<a id="source-enable"></a> <a id="source-disable"></a> <a id="source-toggle"></a> <a id="source-isenabled"></a> <a id="source-setrandomdistribution"></a> <a id="source-getrandomdistribution"></a>

Begins random spawning.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Disable

Halts random spawning.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Toggle

Flips random spawning on or off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### IsEnabled

Reports whether the **Random Timed Spawner** component is currently spawning entities.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetRandomDistribution

Chooses which random distribution decides where the **Random Timed Spawner** component drops the entities it spawns.

**Parameters**
Type: `AZ::RandomDistributionType`

**Return**
None

**Scriptable**
Yes

### GetRandomDistribution

Gives back the random distribution type for the **Random Timed Spawner** component.

**Note**
In Lua, the value comes back as a number:
`0` – Normal distribution
`1` – Uniform Real distribution

**Parameters**
None

**Return**
Type: `AZ::RandomDistributionType`

**Scriptable**
Yes


Prerequisites: [owning section or bus context](properties.md).
