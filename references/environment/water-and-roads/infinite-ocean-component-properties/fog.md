# Infinite Ocean Component Properties: Fog, Caustic

<a id="source-fog"></a> <a id="source-caustic"></a>

These fog parameters govern the thickness and tint of the ocean's underwater fog, modeling how light reflects off, gets absorbed by, and scatters through particulate matter suspended in the water.

**Color**
Sets the tint used to draw the underwater fog.
Default value: `5`, `36`, `32`

**Color Multiplier**
Scales how strong the underwater fog color reads, via this multiplier.
Default value: `0.15`
Valid values: `0` to `1.0`

**Density**
Sets how thick the underwater fog is. Larger values make transparency drop off sooner.
Default value: `0.07`
Valid values: `0` to `1.0`

**Near Fog Color**
Fades the underwater fog tint toward this color in shallow areas.
Stick with the default or pick a near-black color.
Default value: `1`, `7`, `5`

**Example Low Density**
Here the **Density** parameter sits low, leaving the water clearer so the pier's legs and the sand stay visible.

Illustration: Example Infinite Ocean component with low fog density. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).

**Example High Density**
Here the **Density** parameter sits high, turning the water cloudier and hiding detail such as the pier's legs and the sand.

Illustration: Example Infinite Ocean component with high fog density. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).

### Caustic

The caustic parameters below shape how refracted light rays animate and cast onto objects sitting beneath the ocean surface.

**Enable Caustics**
Casts the ocean's caustic effect onto geometry under the ocean surface.
Default value: `True`

**Depth**
The deepest point below the ocean height, in meters, where caustic effects still show.
Default value: `8`
Valid values: `0` to `100.0`

**Intensity**
Sets how bright the light is in the ocean caustic effect. At `0` caustics switch off. Values just above zero read strongly, so jumping from `0` to `0.01` is an abrupt change, for example.
Default value: `1`
Valid values: `0` to `10.0`

**Tiling**
Sets how much the ocean caustic effect tiles. Smaller values stretch it out while larger ones pack the detail tighter.
Default value: `2`
Valid values: `0.10` to `10.0`

**Distance Attenuation**
Sets the falloff distance, measured from the camera, over which the ocean's caustic effects apply.
Smaller values keep caustics nearer the camera.
Bigger values push caustics out away from the camera.
Default value: `10`.
Valid values: `0` to `100.0`

**Example Caustics**
Below is a sample of how light plays across the water under the surface.

Illustration: Example Infinite Ocean component with the caustic parameters. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).


Prerequisites: [owning Infinite Ocean Component Properties context](general.md).
