# PhysX Scene Queries: Shapecast, Overlap

<a id="source-shapecast"></a> <a id="source-overlap"></a>

A shapecast query works much like a raycast, except it also takes a shape alongside the point and direction. That shape is dragged along the ray to sweep out a volume, and anything crossing the volume comes back from the query.

**Example**
Shaped like a sphere, the shapecast query crosses both the rectangle and pentagon entities.

Illustration: Shapecast query example in PhysX. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-scene-queries.md)).

Run a shapecast query through the `WorldRequestBus`.

**Example ShapeCast Closest**

```
Physics::ShapeCastRequest request;
Physics::RayCastHit result;
WorldRequestBus::BroadcastResult(result, &WorldRequests::ShapeCast, request);
```

As with raycasting, a multiple version exists for gathering every object that crosses the volume.

**Example ShapeCast Multiple**

```
Physics::ShapeCastRequest request;
vector<Physics::RayCastHit> results;
WorldRequestBus::BroadcastResult(results, &WorldRequests::ShapeCastMultiple, request);
```

**Note**
How many hits a `ShapeCastMultiple` query gathers can be capped. Set the **Shapecast Buffer Size** value in the **PhysX Configuration** window. For more information, see [World Configuration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-global.md#physx-configuration-global-world).

**ShapeCastRequest Properties**

| Property | Description |
| --- | --- |
| m_distance | Maximum distance along `m_direction` to test. |
| m_start | Transform in world space where the shape cast begins. |
| `m_direction` | Direction to cast. The vector must be normalised. |
| m_shapeConfiguration | Shape that should be swept along the ray. |
| m_collisionGroup | Specifies which layers to test against. Use this property to test only against specific layers. |
| m_filterCallback | Custom callback function provided by the game to filter out specific objects. |
| `m_queryType` | Includes static, dynamic, or both. |

### Overlap

Overlap queries are the simplest, since they skip direction and distance entirely. An overlap query just returns every object crossing a shape at a given spot in the world. Only a multiple version of this method exists.

**Example**
The overlap query is a sphere shape crossing both entities.

Illustration: Overlap query example in PhysX. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-scene-queries.md)).

**Example Overlap Closest**

```
Physics::OverlapRequest request;
vector<Physics::OverlapHit> results;
WorldRequestBus::BroadcastResult(results, &WorldRequests::Overlap, request);
```

**Note**
How many hits an `Overlap` query gathers can be capped. Set the **Overlap Query Buffer Size** value in the **PhysX Configuration** window. For more information, see [World Configuration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-global.md#physx-configuration-global-world).

**OverlapRequest Properties**

| Property | Description |
| --- | --- |
| m_pose | Transform in world space of the shape. |
| `m_shapeConfiguration` | Shape to use for the overlap. |
| `m_collisionGroup` | Specifies which layers to test against. Use this to test only against specific layers. |
| `m_filterCallback` | Custom callback function provided by the same to filter out specific entities. |
| `m_queryType` | Includes static, dynamic, or both. |

**OverlapHit Properties**

| Property | Description |
| --- | --- |
| `m_body` | Body that was hit. |
| `m_shape` | Shape on the body that was hit. |
| `m_material` | Material on the shape that was hit. |


Prerequisites: [owning PhysX Scene Queries context](raycast.md).
