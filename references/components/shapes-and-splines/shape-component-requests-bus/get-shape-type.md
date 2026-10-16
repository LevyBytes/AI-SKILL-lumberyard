# ShapeComponentRequestsBus: ShapeComponentRequestsBus, GetShapeType, IsPointInside, DistanceFromPoint

<a id="source-shapecomponentrequestsbus"></a> <a id="source-getshapetype"></a> <a id="source-ispointinside"></a> <a id="source-distancefrompoint"></a>

Deals with requests for the services the Shape component supplies.

### GetShapeType

Fetches what kind of shape a component is.

**Syntax**

```
AZ::Crc32 GetShapeType()
```

**Returns:** A Crc32 value identifying the current component's shape type.

**Return Type:** `AZ::Crc32`

**Default Return:** `AZ::Crc32()`

### IsPointInside

Tests whether a given point falls inside or outside a shape.

**Syntax**

```
bool IsPointInside(const AZ::Vector3& point)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| point | AZ::Vector3 | The coordinates of the point under test. |

**Returns:** A `bool` reporting whether the point lies inside or outside.

**Return Type:** `bool`

**Default Return:** `false`

### DistanceFromPoint

Fetches how far the given point sits from the shape, at minimum.

**Syntax**

```
float DistanceFromPoint(const AZ::Vector3& point)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| point | AZ::Vector3 | The coordinates of the point whose distance is being measured. |

**Returns:** A float giving the point's distance from the shape.

**Return Type:** `float`

**Default Return:** `0.f`
