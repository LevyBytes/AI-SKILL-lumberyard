# Movement Attribute: Movement Attribute

<a id="source-movement-attribute"></a> <a id="source-movement-attribute-1"></a>

The **Movement** attribute is where you set how the particle's movement is controlled.

For the **Air Resistance**, **Gravity Scale**, **Turbulence 3D Speed**, **Turbulence Size**, and **Turbulence Speed** parameters, a **Random** value plus **Strength Over Emitter Lifetime** and **Strength Over Particle Lifetime** curves are available.

**Movement Attribute Parameters**

| Name | Description |
| --- | --- |
| Min visible segment length | (Trail Emitter (CPU) only) Tail particles show only after they have traveled the set distance. Default value: false |
| Min visible distance | (Trail Emitter (CPU) only) Sets the smallest gap between a trail segment's start and end. Any segment shorter than this turns transparent. Valid values: `0+`Default value: `0` |
| Speed | Sets the starting speed of particles. A Random value plus a Strength Over Emitter Lifetime curve are available. Valid values: anyDefault value: `5` |
| Acceleration | The XYZ entries fix a constant acceleration that world space applies to the particles. Valid values: anyDefault value: `0`, `0`, `0` |
| Inherit Velocity | Sets how much of the starting velocity carries over from the particle's parent. For indirect particles that source is the parent particle's velocity; for direct particles it is the emitter's velocity. Valid values: anyDefault value: `0` |
| Bind Emitter to Camera | (CPU only) Snaps the emitter onto the main camera's position. Together with Space Loop, it's handy for a rain or snow effect the player can't outrun. Default value: false |
| Space Loop | (CPU only) Cycles particles within a region around the camera, bounded by Camera Min/Max Distance (under the Visibility tab). This is handy for a rain or snow effect with an effectively endless spawning area. Default value: false |
| Air Resistance | Particles act as though pushing against resistance and lose speed over time. Valid values: `0+`Default value: `0` |
| Gravity Scale | Scales world gravity by a multiple before applying it to particles. For most physicalized particles, use 1 (and rely on air resistance for drag). Buoyant particles such as smoke take a negative value. Valid values: anyDefault value: `0`, `0`, `0` |
| Turbulence 3D Speed | Adds a 3D, random, turbulent motion to the particle at the set average speed. Valid values: `0+`Default value: `0` |
| Turbulence Size | Adds a spiral motion to the particle at the set radius. The spiral's axis comes from the particle's velocity. Valid values: `0+` |
| Turbulence Speed | When Turbulence Size is above 0, sets the angular speed of the spiral motion, in degrees/second. Valid values: anyDefault value: `0` |
| Target Attraction | Sets how particles act when the emitter is tied to a target. By default, every particle is drawn toward any target the emitter links to; these parameters tailor that behavior.Valid values: anyDefault value: `0` |
