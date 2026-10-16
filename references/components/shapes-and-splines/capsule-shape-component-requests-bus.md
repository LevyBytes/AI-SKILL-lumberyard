# CapsuleShapeComponentRequestsBus: CapsuleShapeComponentRequestsBus, GetCapsuleConfiguration, SetHeight, SetRadius

<a id="source-capsuleshapecomponentrequestsbus"></a> <a id="source-getcapsuleconfiguration"></a> <a id="source-setheight"></a> <a id="source-setradius"></a>

The services that the Capsule Shape Component supplies.

### GetCapsuleConfiguration

Fetches the capsule configuration.

**Syntax**

```
CapsuleShapeConfiguration GetCapsuleConfiguration()
```

**Returns:** The capsule configuration.

**Return Type:** `CapsuleShapeConfiguration`

**Default Return:** `CapsuleShapeConfiguration`()

### SetHeight

Sets the capsule's full end-to-end height, counting the cylinder along with both caps.

**Syntax**

```
void SetHeight(float newHeight)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newHeight | float | The capsule's new height. |

### SetRadius

Sets the capsule's radius.

**Syntax**

```
void SetRadius(float newRadius)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newRadius | float | The capsule's new radius. |
