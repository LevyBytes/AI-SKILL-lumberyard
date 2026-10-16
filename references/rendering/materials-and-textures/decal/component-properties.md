# Decal: Decal, Decal Component Properties, EBus Request Bus Interface, SetVisibility, Show

<a id="source-decal"></a> <a id="source-decal-1"></a> <a id="source-decal-component-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-setvisibility"></a> <a id="source-show"></a>

Reach for the **Decal** component when you want to drop a decal onto an entity.

### Decal Component Properties

These are the properties carried by the **Decal** component:

**Visible**
When checked, the decal is shown.

**Projection Type**
Chooses which way the decal projects: **Planar**, **On Terrain**, or **On Terrain and Static Objects**.
Default value: Planar

**Material**
Points to the decal's material file.

**Sort Priority**
Where this decal sorts against the other decals in the system.
Valid values: 0 – 255
Default value: 16

**Depth**
How deep deferred decals project.
Valid values: 0 – 10
Default value: 1

**Offset**
Lets you nudge the decal away from the entity's own position.
Default value: 0,0,0

**Opacity**
How transparent the decal appears (deferred decals only).

**Deferred**
Reads **No** for the **Planar** and **On Terrain Projection Type** options, and **Yes** for **On Terrain and Static Objects**.

**Max view distance**
The greatest range from which this decal stays visible.

**View distance multiplier**
Multiplies the fade-out camera distance that gets computed automatically.

**Minimum spec**
The lowest spec at which the decal stays active.

### EBus Request Bus Interface

Talk to the other components in your game through the EBus interface using the request function below.

For background on the event bus (EBus) interface, see Working with the Event Bus (EBus) system.

### SetVisibility

Forces the decal's visibility to a specific value (true/false).

**Parameters**
`true` or `false`

### Show

Shows the decal.

**Parameters**
None
