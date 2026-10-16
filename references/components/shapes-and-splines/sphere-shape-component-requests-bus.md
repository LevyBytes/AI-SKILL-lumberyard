# SphereShapeComponentRequestsBus: SphereShapeComponentRequestsBus, GetSphereConfiguration, SetRadius

<a id="source-sphereshapecomponentrequestsbus"></a> <a id="source-getsphereconfiguration"></a> <a id="source-setradius"></a>

The services that the Sphere Shape Component supplies

### GetSphereConfiguration

Fetches the sphere configuration.

**Syntax**

```
SphereShapeConfiguration GetSphereConfiguration()
```

**Returns:** The sphere configuration.

**Return Type:** `SphereShapeConfiguration`

**Default Return:** `SphereShapeConfiguration`()

### SetRadius

Applies the given radius to the sphere shape component.

**Syntax**

```
void SetRadius(float newRadius)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newRadius | float | The radius for the sphere shape. |
