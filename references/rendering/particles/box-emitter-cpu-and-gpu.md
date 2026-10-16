# Box Emitter \(CPU and GPU\): Box Emitter \(CPU and GPU\), Box Emitter (CPU and GPU)

<a id="source-box-emitter-cpu-and-gpu"></a> <a id="source-box-emitter-cpu-and-gpu-1"></a>

With the **Box** emitter, particles are released across the shape's axial coordinate system. That makes it well suited for building elaborate planar and rectangular effects.

Below is how the **Box** emitter looks inside the **Preview** viewport.

These are the parameters available for the **Box** emitter.

**Box Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Emitter Size XYZ | Sets the size of the box emitter in meters. Valid values: 0+ (radius)Default value: 5 |
| Confine XYZ | Keeps the particles rendering inside the box dimensions on every axis. Default value: false |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: any Default value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis the velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
