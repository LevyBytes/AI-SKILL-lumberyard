# Ebus Request Bus Interface: Ebus Request Bus Interface

<a id="source-ebus-request-bus-interface"></a> <a id="source-ebus-request-bus-interface-1"></a>

`Vegetation::SpawnerRequestBus` and `Vegetation::AreaInfoBus` are the interfaces that the **Vegetation Layer Spawner** component relies on.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

To talk to other components in your game, call the request functions below over the EBus interface.

The following EBus requests go with the `Vegetation::SpawnerRequestBus` interface.

****

| Request Name | Description | Parameters | Return | Scriptable? |
| --- | --- | --- | --- | --- |
| GetAreaPriority | Returns the vegetation area's priority within the layer; larger numbers rank higher. | None | Float | Yes |
| SetAreaPriority | Assigns the vegetation area's priority within the layer. | Float | None | Yes |
| GetAreaLayer | Returns the layer the vegetation area belongs to. | None | Float | Yes |
| SetAreaLayer | Assigns the layer for the vegetation area. | AreaLayer | None | Yes |
| GetAreaProductCount | Returns how many instances are currently spawned in the vegetation area. | AZ::u32 | None | Yes |
| GetInheritBehavior | Returns the Inherit Behavior setting, which governs whether a parent entity's shapes, modifiers, and filters reach this area. | Bool | None | Yes |
| SetInheritBehavior | Assigns the Inherit Behavior setting. | None | Bool | Yes |
| GetAllowEmptyMeshes | Returns the Allow Empty Meshes setting, which governs whether empty meshes from the Vegetation Asset List spawn as empty spaces. | Bool | None | Yes |
| SetAllowEmptyMeshes | Assigns the Allow Empty Meshes setting. | None | Bool | Yes |
| GetFilterStage | Returns the filter stage. With PreProcess, vegetation filters run ahead of vegetation modifiers; with PostProcess, they run after. | FilterStage | None | Yes |
| SetFilterStage | Assigns the filter stage. | None | FilterStage | Yes |

The following EBus requests go with the `Vegetation::AreaInfoBus` interface.

****

| Request Name | Description | Parameters | Return | Scriptable? |
| --- | --- | --- | --- | --- |
| GetPriority | Returns the layer and area priorities folded together into one global priority value. | None | Float | Yes |
| GetEncompassingAabb | Returns the axis-aligned bounding box covering the whole vegetation area. | None | AZ::Aabb | Yes |
| GetProductCount | Returns how many instances are currently spawned in the vegetation area. Identical to GetAreaProductCount. | None | AZ::u32 | Yes |
| GetChangeIndex | Returns a counter that climbs with every refresh of the spawner area since it was created. | None | AZ::u32 | Yes |
