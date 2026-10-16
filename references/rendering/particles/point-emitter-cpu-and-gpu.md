# Point Emitter \(CPU and GPU\): Point Emitter \(CPU and GPU\), Point Emitter (CPU and GPU)

<a id="source-point-emitter-cpu-and-gpu"></a> <a id="source-point-emitter-cpu-and-gpu-1"></a>

The **Point** emitter releases particles in a spherical spread out from the origin. That lets you tune the spread angle to build elaborate conical and spherical effects.

These are the parameters available for the **Point** emitter.

**Point Emitter Parameters**

| Parameter | Description |
| --- | --- |
| Spawn Offset | Pushes the spawning of particles spherically outward at a distance from the emitter origin. Valid values: 0+ (radius)Default value: 0 |
| Spawn Pos XYZ | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Spawn Pos XYZ Random | Adds an extra random layer: the XYZ entries set how far random spawning can reach in either direction from the spawn position. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Velocity XYZ | The XYZ entries set the velocity given to particles in world space. The direction of that velocity also fixes the axis that velocity spread wraps around. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault values: 0, 0, 0 |
| Velocity XYZ Random | Adds an extra random layer: the XYZ entries set the random velocity given to particles in world space. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: anyDefault value: 0, 0, 0 |
| Velocity Spread | Limits the angle of the spherical spread along the direction of the velocity XYZ vector. For instance, 360 = Sphere, 180 = Hemisphere, and so forth. A Random value plus a Strength over Emitter Lifetime curve are available. Valid values: 0 – 360Default value: 360 |
