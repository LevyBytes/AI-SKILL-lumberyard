# Circle Emitter \(CPU and GPU\): Circle Emitter \(CPU and GPU\), Circle Emitter (CPU and GPU)

<a id="source-circle-emitter-cpu-and-gpu"></a> <a id="source-circle-emitter-cpu-and-gpu-1"></a>

The **Circle** emitter releases particles across the shape's axial coordinate system (refer to the diagram below). That makes it well suited for building elaborate circular and cylindrical effects.

Below is how the **Circle** emitter looks inside the **Preview** viewport.

These are the parameters available for the **Circle** emitter.

**Circle Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Emitter Size | Sets the size of the circle emitter in meters. Valid values: 0+ (radius)Default value: 5 |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any Default value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Spawn Pos Increment XYZ | Each following particle spawns at stepped positions along the axis across the emitter size, driven by a percentage. As an example, a value of 20 means one particle spawns at every 20% step along the axis, so 5 particles fill the axis to reach 100%. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any (percentage)Default value: 0 |
| Spawn Pos Increment XYZ Random | Supplies a further randomization layer so each particle spawns at percentages across the axis, on its own apart from the Spawn Pos Increment parameter. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: any (percentage)Default value: 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis that velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
