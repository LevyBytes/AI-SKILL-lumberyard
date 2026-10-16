# CylinderShapeComponentRequestsBus: CylinderShapeComponentRequestsBus, GetCylinderConfiguration, SetHeight, SetRadius

<a id="source-cylindershapecomponentrequestsbus"></a> <a id="source-getcylinderconfiguration"></a> <a id="source-setheight-1"></a> <a id="source-setradius-1"></a>

The messages for the Cylinder Shape component pass through this EBus interface.

### GetCylinderConfiguration

Fetches the cylinder configuration.

**Syntax**

```
CylinderShapeConfiguration GetCylinderConfiguration()
```

**Returns:** The cylinder configuration.

**Return Type:** `CylinderShapeConfiguration`

**Default Return:** `CylinderShapeConfiguration`()

### SetHeight

Sets the cylinder's height.

**Syntax**

```
void SetHeight(float newHeight)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newHeight | float | The cylinder's height. |

### SetRadius

Sets the cylinder's radius.

**Syntax**

```
void SetRadius(float newRadius)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newRadius | float | The cylinder's radius. |
