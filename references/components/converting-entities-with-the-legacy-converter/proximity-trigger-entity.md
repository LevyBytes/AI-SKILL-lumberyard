# Converting Entities With The Legacy Converter: Proximity Trigger Entity, Tag Point Entity

<a id="source-proximity-trigger-entity"></a> <a id="source-tag-point-entity"></a>

A proximity trigger entity becomes a component entity carrying both a **Box Shape** component and a **Trigger Area** component.

| Settings in Proximity Trigger Entity | Converted Settings in Box Shape Component |
| --- | --- |
| Entity Properties : DimX | Dimensions : x |
| Entity Properties : DimY | Dimensions : y |
| Entity Properties : DimZ | Dimensions : z |

### Tag Point Entity

A tag point entity turns into an empty component entity.

Prerequisites: [owning Converting Entities With The Legacy Converter context](converting-your-legacy-entities.md).
