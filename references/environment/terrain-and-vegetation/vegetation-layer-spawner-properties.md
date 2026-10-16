# Vegetation Layer Spawner Properties: Vegetation Layer Spawner Properties

<a id="source-vegetation-layer-spawner-properties"></a> <a id="source-vegetation-layer-spawner-properties-1"></a>

These are the properties carried by the **Vegetation Layer Spawner** component:

****

| Name | Description |
| --- | --- |
| Override Preview Settings | Determines whether the preview draws from your custom settings or the defaults. Turning it on reveals extra related properties. |
| Pin Preview to Shape | The shape entity you name fixes where the preview sits and how big it is. Clearing the target entity reveals Preview Position and Preview Size. |
| Preview Position | Sets a world-space offset for the center of the box, which is sampled to fill the preview window. |
| Preview Size | Sets a world-space scale for the box dimensions that the preview windows sample for their values. |
| Constrain to Shape | When on, restricts the preview widgets to content inside the component's shape rather than letting it fill the whole image. |
| Layer Priority | Sets a top-level priority, or depth, that orders and processes vegetation against other layers. Every foreground layer is handled and may plant vegetation ahead of all background layers. |
| Sub Priority | Sets a priority that orders and applies vegetation areas sharing a layer. Higher-priority vegetation layers run before lower-priority ones. |
| Inherit Behavior | Lets certain vegetation layer components draw on the filters and modifiers attached to a parent entity within a vegetation layer blender hierarchy. |
| Allow Empty Meshes | Lets unspecified or invalid meshes plant and stake out space. Spawners normally plant only visible vegetation instances, which take up space and block other vegetation from planting. By default, unspecified or invalid meshes are skipped. |
| Filter Stage | Sets when vegetation filters run. Individual vegetation filters may override it. For more information, see the text following this table. |

On the **Filter Stage** property, the **PreProcess** option processes faster than **PostProcess**, which instead favors accuracy.
+ **PreProcess** – Runs vegetation filters ahead of modifiers. Fewer instances then reach the modifiers, which usually speeds things up. The catch is that modifiers affecting slope, altitude, and the like might change the very criteria that would have filtered an instance out, since filtering first means the modified data never gets re-checked.
+ **PostProcess** – Runs vegetation modifiers ahead of filters. Every candidate instance therefore passes through the modifiers before filters strip them away. The extra math makes this path slower, but it guarantees that vegetation whose filter criteria changed is filtered out correctly.

**Example**
Suppose a **Vegetation Altitude Filter** is configured to drop vegetation below 32 meters, while a **Vegetation Position Modifier** shifts vegetation 5 meters to the left, and the starting **Vegetation Layer Spawner** sits in a box at 32 meters. Under **PreProcess** (A), the filter runs first and the modifier then nudges vegetation left into the canyon. Under **PostProcess** (B), the modifier slides vegetation left into the canyon first, after which the filter runs and removes whatever falls below 32 meters.

Illustration: Filter Stage with PreProcess option and PostProcess option. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-layer-spawner-properties.md)).
