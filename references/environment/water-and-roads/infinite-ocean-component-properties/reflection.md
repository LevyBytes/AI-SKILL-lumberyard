# Infinite Ocean Component Properties: Reflection, Advanced, Tessellation Examples

<a id="source-reflection"></a> <a id="source-advanced"></a> <a id="source-tessellation-examples"></a>

The reflection parameters below cover the reflection texture map's resolution (derived from screen size times resolution scale) plus a group of flags the reflection system applies whenever the camera sits above the ocean.

**Resolution Scale**
How much of the screen resolution feeds rendering of the ocean reflections.
Default value: `0.50`
Valid values: `0` to `1.0`

**Reflect Entities**
Chooses whether entities show up when the ocean's reflections are drawn.
Default value: `True`

**Reflect Objects**
Chooses whether entities that carry the **Mesh** component show up when the ocean's reflections are drawn.
Default value: `True`

**Reflect Terrain**
Chooses whether terrain detail materials show up when the ocean's reflections are drawn.
Default value: `True`

**Reflect Particles**
Chooses whether particles show up when the ocean's reflections are drawn. Picture a torch in your level lit by a flame particle effect: set this to `false` and that flame stops reflecting into the ocean.
Default value: `True`

### Advanced

You'll seldom need to touch the advanced parameters. The **Tessellation** parameter, for one, should be set a single time rather than updated during runtime.

**Tessellation**
Sets how much the ocean water surface geometry is tessellated. For more information, see [Tessellation Examples](reflection.md).
The **Tessellation** parameter shapes the 3D mesh of the ocean triangles. Bumping it up adds polygons and smooths the ocean surface, at a steeper performance cost.
Default value: `85`
Valid values: `10` to `500`

**Godrays Enabled**
Switches on god rays (sun beams) showing up beneath the ocean surface.
Default value: `True`

**Underwater Distortion**
Sets how much of the scene gets distorted as it renders while the camera is underwater. As a best practice, keep the value under `10`.
Default value: `1`
Valid values: `0` to ∞

### Tessellation Examples

The **Infinite Ocean** component exposes controls for the tessellation level (the count of vertices and polygons) of the generated mesh that forms the ocean surface.

**Note**
The recommendation is to set and tune the **Tessellation** parameter just once to nail the look you want for your level. You can change it at run time, but that makes Lumberyard rebuild the mesh and can throw an unwanted performance hitch. If a run-time change is unavoidable, do it under controlled conditions where the change stays hidden.

**Example Tessellation = 10, low setting**

Illustration: Example Infinite Ocean component with low value for tessellation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).
Dropping to lower settings takes a clear toll on visual quality.

Illustration: Example Infinite Ocean component with low value for tessellation as it renders in-game. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).
Below, that drop in quality stands out more once **Waves Size** is raised. With fewer vertices left to displace in the simulation, the waves lose their definition.

Illustration: ExampleInfinite Ocean component with low tessellation and waves. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).

**Example Tessellation = 85, default setting**

Illustration: Example Infinite Ocean component with default value for tessellation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).
For most situations, the default **Tessellation** parameter does the job.

Illustration: Example Infinite Ocean component with default value for tessellation as it renders in-game. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).
Smaller **Waves Amount** values go better with larger **Waves Size** values, while the added tessellation evens out the ocean surface.

Illustration: Example Infinite Ocean component with default values for tessellation and waves. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).

**Example Tessellation = 500, high setting**

Illustration: Example Infinite Ocean component with high value for tessellation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).
In the case below, pushing **Tessellation** higher barely moves the visual quality.

Illustration: Example Infinite Ocean component with high value for tessellation as it renders in-game. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).
A high **Waves Amount** value makes for a choppier ocean surface, which is why raising the **Tessellation** value helps.

Illustration: Example Infinite Ocean component with high value for tessellation and waves. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-properties.md)).


Prerequisites: [owning Infinite Ocean Component Properties context](general.md).
