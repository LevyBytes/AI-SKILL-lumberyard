# River: River, Simple Motion, Slice Favorites, Snow, Overview, River, River Properties

<a id="source-river-simple-motion-slice-favorites-snow"></a> <a id="source-overview"></a> <a id="source-river"></a> <a id="source-river-1"></a> <a id="source-river-properties"></a>

****

| --- |
| This is a [preview] feature whose behavior may still change. |

With the **River** component you can cut riverbeds into terrain and fill them with flowing water. To give the impression of moving water, the **River** component relies on 2D materials. It works best for flat rivers that run along level terrain. For rivers that descend a slope, chain several rivers together and break them up with the occasional waterfall.

A **River** depends on the **[Spline](../../components/shapes-and-splines/spline/properties.md)** component to define its course along the x, y, and z axes. Once a river is placed, its spline points remain editable.

The **River** component is only available once you [enable](../../rendering/lighting-and-shadows/lighting-arc/ebus-request-bus-interface.md) the **Roads and Rivers** gem. For more information, see [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

Illustration: Example animation of the River component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-river.md)).

**Topics**
+ [River Properties](river.md)
+ [Working with the River Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-the-river-component.md)
+ [River Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-river-riverrequestbus-interface-ebus.md)

### River Properties

Illustration: River component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-river.md)).

The **River** component exposes the properties below.

****

| Name | Description |
| --- | --- |
| Global width | Controls how wide the river is. |
| Per-Vertex Width Modifiers | Adjusts the width at one vertex by adding to or subtracting from the Global width. For more information, see [Modifying the River Width](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-the-river-component.md#modifying-river-width). |
| Elements | The points, or vertices, of the river. Each vertex takes either a positive or a negative value. |
| Segment length | The length of an individual segment. Shorter segments raise the polycount that defines the river's curve. Use lower values when you want a river with smooth corners. |
| Tile length | The length of the river's texture. Tune this together with Segment Length so textures don't stretch. |
| Sort priority | A priority you can assign for cases where one river overlaps another. |
| View distance multiplier | How far away the river stays visible. It defaults to 1, and raising it extends the visibility range. |
| Minimum spec | The lowest system configuration level at which the effect shows. Configurations below the chosen value cause the river to disappear. Pick from Low, Medium, High, VeryHigh, and Never.Default value: **Low** |
| Tile width | The width of the river's texture. |
| Depth | How deep the river is. |
| River material | The river's material file. For more information, see [Setting River Material Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-the-river-component.md#setting-river-material-properties). |
| Cap at Depth | When selected, fog only renders down to the riverbed. When cleared, fog keeps rendering past the river's specified depth. |
| Density | How thick the fog looks. Larger values produce denser fog. |
| Color | The fog's color. |
| Affected by Sun | When selected, the Sun color value in the [Time of Day Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-day-sun-params.md) tints the river's fog color. |
| Shadowing | Controls how dark shadows are on the river's surface. Turn on the console variable `r_FogShadowsWater` by setting it to `1` to use this parameter. For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md). |
| Caustics - Enabled | Turns on caustics – the light rays the water surface reflects or refracts. |
| Intensity | How strong the normals are while caustics are generated. |
| Height | How far above the water surface the caustics remain visible. |
| Tiling | How the normals tile while caustics are generated. |
| Physics - Enabled | Binds the river to CryPhysics. |
| Speed | How quickly physicalized objects drift along the river. Negative values push objects the other way. |
| Border width | The width of the sloped border along the river's edges. |
| Embankment height | The height of the sloped edges of the river. When the river sits at ground level, give it an embankment height so it reads as flowing. |
| Depth of the river bed | The depth of the trench carved out below the river. |
| River bed width offset | The riverbed's width relative to the river's own width. At 0 the riverbed matches the river width; at -1 it becomes one meter narrower, and so on. |
| Erase width | How far back from the river's edges vegetation gets cleared. Use `0` to clear only the vegetation sitting on the river. Positive values widen the cleared band beyond the river's edge, while negative values leave some vegetation inside the river's borders.  For more information, see [Erasing River Vegetation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-the-river-component.md#erasing-river-vegetation). |
| Erase variance | Adds randomness to vegetation removal so the edge reads more naturally. |
