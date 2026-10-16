# BoxShapeComponentRequestsBus: BoxShapeComponentRequestsBus, GetBoxConfiguration, SetBoxDimensions

<a id="source-boxshapecomponentrequestsbus"></a> <a id="source-getboxconfiguration"></a> <a id="source-setboxdimensions"></a>

The services that the Box Shape component supplies.

### GetBoxConfiguration

Fetches the box configuration.

**Syntax**

```
BoxShapeConfiguration GetBoxConfiguration()
```

**Return Type:** `BoxShapeConfiguration`

**Default Return:** `BoxShapeConfiguration()`

### SetBoxDimensions

Gives the Box Shape new dimensions.

**Syntax**

```
void SetBoxDimensions(AZ::Vector3 newDimensions)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newDimensions | AZ::Vector3 | The sizes to apply along the X, Y, and Z axes. |
