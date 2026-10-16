# Emitter Attribute: Emitter Attribute

<a id="source-emitter-attribute"></a> <a id="source-emitter-attribute-1"></a>

The **Emitter** attribute is where you set how the location and spawning behavior of the particle and emitter shape are controlled. The parameters refresh according to the type you pick.

**Emitter Attribute Parameters**

| Name | Description |
| --- | --- |
| Particle Type | Sets whether the emitter is a CPU or GPU type. |
| Emitter Shape Type | Sets the emitter shape type. |
| Relative Particle Movement | Sets how the particle moves within the emitter's space. Below is an example of particles emitted upward from an emitter: Default value: **No** |
| Parameter Inheritance | Sets the source for the default (starting) effect parameters. The chosen source brings these consequences:To return parameters to the default values found in the `DefaultParticleEmitters.xml` file, right-click the parameter and pick **Reset to default**. You can adjust the project's default values through that same file. Saving effects to `.xml` libraries writes out only the non-default values. Loading effects back from those `.xml` libraries uses whatever default values currently apply to the effect's inheritance as the base.When you change a parent effect's parameters, the unchanged parameters of every child (and descendant) that has **Parent** selected refresh right away. |
| Spawn Indirection | This parameter takes the following values: This parameter works only within the same CPU or GPU particle type. |
| Attach Type | Sets where emission occurs when the parent emitter carries geometry. Default value: **None** |
| Attach Form | Sets which elements of the geometry particles emit from. Default value: **Vertices** |
| Count | Sets the total count of particles active at once and thereby fixes the emission rate (Count/Particle Lifetime). You can set a Random value and the Strength Over Emitter Life curve. Valid values: `0+` |
| Maintain Density | Raises the emission rate (and particle count) as an emitter moves, so it holds the same spatial density it had when still. You can scale that increase from 0 to 1. Valid values: `0+` |
| Continuous | When false, releases every particle at once and then dies. When true, releases particles steadily across the emitter lifetime. When true with Emitter Lifetime = 0, releases particles steadily at a rate of Count/Particle Lifetime per second, with no end. Default value: false |
| Spawn Delay | Holds back the emitter's start for the set time. This is handy for delaying subeffects relative to the overall emitter creation time. A Random value is available.Valid values: `0+`Default value: `0` |
| Emitter Lifetime | When Continuous = true, sets the emitter's lifetime. Emitter lifetime has no bearing on noncontinuous effects, which always vanish as soon as they finish emitting their particles. A Random value is available.Valid values: `0+`Default value: `0` (infinite lifetime) |
| Pulse Period | When greater than 0 and Continuous = false, restarts the emitter over and over at this interval. A Random value is available.Valid values: anyDefault value: `0` |
| Orient to Velocity | Locks the particle x-axis to the velocity direction. You can still apply Rotation parameters to turn the particle further. Default value: false |
| Position Offset | The XYZ entries set where particles spawn relative to the emitter itself, measured in emitter space. Valid values: any Default values: `0`, `0`, `0` |
| Random Offset | The XYZ entries set the extent of a random spawning box in either direction, out from the position offset. Valid values: any Default values: `0`, `0`, `0` |
| Offset Roundness | Sets what fraction of the spawning volume's corners are rounded. Valid values: `0` (box shape) to `1` (ellipsoid shape)Default value: `0` |
| Offset Inner Fraction | Sets the ratio of inner to outer spawning volume. Valid values: `0` (spawn throughout the whole volume) to `1` (spawn only at the surface)Default value: `0` |
