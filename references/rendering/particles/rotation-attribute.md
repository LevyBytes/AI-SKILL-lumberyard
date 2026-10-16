# Rotation Attribute: Rotation Attribute

<a id="source-rotation-attribute"></a> <a id="source-rotation-attribute-1"></a>

The **Rotation** attribute is where you set how the particle's rotation is controlled.

**Rotation Attribute Parameters**

| Name | Description |
| --- | --- |
| Init Angles | The XYZ entries set the spawn-time starting angle of particles, in degrees. With Facing = Camera particles, only the y-axis counts, standing for screen-space rotation. With 3D particles, every axis counts, standing for emitter local space. Valid values: anyDefault value: `0` |
| Random Angles | The XYZ entries set the random variation (bidirectional), in degrees, on Init Angles. Valid values: `0+`Default value: `0` |
| Rotation Rate X, Y, Z | Sets the constant particle rotation in degrees/second. The axes match Init Angles. A Random value plus Strength Over Emitter Lifetime and Strength Over Particle Lifetime curves are available. Valid values: anyDefault value: `0` |
