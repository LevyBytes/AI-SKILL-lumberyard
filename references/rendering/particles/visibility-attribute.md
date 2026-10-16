# Visibility Attribute: Visibility Attribute

<a id="source-visibility-attribute"></a> <a id="source-visibility-attribute-1"></a>

The **Visibility** attribute is where you set how the particle's visibility is controlled.

**Visibility Attribute Parameters**

| Name | Description |
| --- | --- |
| Camera Non Facing Fade | When on, this parameter tunes each particle's transparency by its angle to the camera. You can set it to fade out particles at steep angles, which masks the look of thin polygons. Use the **Fade Curve** tool to dial the fade against the angle. Default value: false |
| View Distance Adjust | Scales the automatically computed fade-out camera distance. Valid values: `0`+Default value: `1` |
| Camera Min/Max Distance | Sets the camera range across which particles render. A default of 0 means an unlimited range. Valid values: `0`+Default value: `0` |
| Camera Distance Offset | Pushes the emitter away from the camera. Valid values: anyDefault value: `0` |
| Fade Strength Min/Max Distance | (GPU only) Sets the camera distance at which particles fade. Default value: `0`, `0` |
| Sort Offset | Biases the distance used for sorting, which lets you tailor the sort order inside an emitter tree. Out of the box, subemitters draw in their listed order within the effect; once the bias reaches 0.01 or above, that order is overridden. Bump the bias higher to position the emitter against other transparent objects in the level. Valid values: anyDefault value: `0` |
| Sort Bounds Scale | Sets the emitter point used for sorting. `1` = bounds nearest `0` = origin `-1` = bounds farthestValid values: anyDefault value: `0` |
| Draw Near | Renders particles in a near first-person space (with weapons). Default value: false |
| Draw on Top | Renders particles over everything else (no depth test). Default value: false |
| Visible Indoors | For use in vis areas. Default value: Both |
| Visible Underwater | For use with ocean and water volumes. Default value: Both |
