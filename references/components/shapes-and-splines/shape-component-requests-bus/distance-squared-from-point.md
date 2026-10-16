# ShapeComponentRequestsBus: DistanceSquaredFromPoint

<a id="source-distancesquaredfrompoint"></a>

Fetches the smallest squared distance between the given point and the shape.

**Syntax**

```
float DistanceSquaredFromPoint(const AZ::Vector3& point)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| point | AZ::Vector3 | The coordinates of the point whose squared distance is being measured. |

**Returns:** A float holding the smallest squared distance between the given point and the shape.

**Return Type:** `float`

**Default Return:** `0.f`


Prerequisites: [owning ShapeComponentRequestsBus context](get-shape-type.md).
