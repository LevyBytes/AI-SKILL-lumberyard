# River Request Bus Interface: River Request Bus Interface

<a id="source-river-request-bus-interface"></a> <a id="source-river-request-bus-interface-1"></a>

Two event bus (EBus) interfaces back the **River** component: `RiverRequestBus`, plus `RoadsandRiversGeometryRequestsBus`, which it has in common with the **Road** component.

Details on `RoadsandRiversGeometryRequestsBus` are in [RoadsAndRiversGeometryRequestsBus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-road.md#component-roadsandriversgeometryrequestsbus-ebus).

The request functions below, called through `RoadsAndRiversGeometryRequestsBus`, let you communicate with the other components in your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| SetWaterVolumeDepth | Assigns the river's water volume depth in meters. | Float | None | Yes |
| GetWaterVolumeDepth | Reads back the river's water volume depth setting in meters. | None | Float | Yes |
| SetTileWidth | Assigns the river's tile width in meters. | Float | None | Yes |
| GetTileWidth | Reads back the river's tile width setting in meters. | None | Float | Yes |
| SetWaterCapFogAtVolumeDepth | Chooses whether fog gets capped at the river's depth. | Boolean | None | Yes |
| GetWaterCapFogAtVolumeDepth | Reads back whether the Cap at Depth fog parameter is on. | None | Boolean | Yes |
| SetWaterFogDensity | Assigns how dense the fog in the water is. | Float | None | Yes |
| GetWaterFogDensity | Reads back the density setting of the fog in the water. | None | Float | Yes |
| SetFogColor | Assigns the color of the fog in the water. | AZ::Color | None | Yes |
| GetFogColor | Reads back the color setting of the fog in the water. | None | AZ::Color | Yes |
| SetFogColorAffectedBySun | Chooses whether the sun tints the fog color. | Boolean | None | Yes |
| GetFogColorAffectedBySun | Reads back whether the Affected by Sun fog parameter is on. | None | Boolean | Yes |
| SetWaterFogShadowing | Assigns how dark shadows are on the river's surface. | Float | None | Yes |
| GetWaterFogShadowing | Reads back the shadow-darkness setting on the river's surface. | None | Float | Yes |
| SetWaterCaustics | Chooses whether caustics are turned on. | Boolean | None | Yes |
| GetWaterCaustics | Reads back whether the caustic setting is on. | None | Boolean | Yes |
| SetWaterCausticIntensity | Assigns the strength of normals while caustics are generated. | Float | None | Yes |
| GetWaterCausticIntensity | Reads back the caustic Intensity parameter setting. | None | Float | Yes |
| SetWaterCausticHeight | Assigns how far above the water surface caustics stay visible. | Float | None | Yes |
| GetWaterCausticHeight | Reads back how far above the water surface caustics stay visible. | None | Float | Yes |
| SetWaterCausticTiling | Assigns how normals tile while caustics are generated. | Float | None | Yes |
| GetWaterCausticTiling | Reads back how normals tile while caustics are generated. | None | Float | Yes |
| SetPhysicalize | Chooses whether Physics is on (binding the river to CryPhysics). | Boolean | None | Yes |
| GetPhysicalize | Reads back whether Physics is enabled. | None | Boolean | Yes |
| SetWaterStreamSpeed | Assigns the speed at which physicalized objects drift along the river. Negative values push objects the other way. | Float | None | Yes |
| GetWaterStreamSpeed | Reads back the speed at which physicalized objects drift along the river. | None | Float | Yes |
