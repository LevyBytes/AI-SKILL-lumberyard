# PhysX Scene Queries: PhysX Scene Queries, Raycast

<a id="source-physx-scene-queries"></a> <a id="source-physx-scene-queries-1"></a> <a id="source-raycast"></a>

Physics raycast and shape cast queries let you find out whether a given line segment crosses physics geometry. You might, say, want to learn which object sits in front of another, or check a line of sight. With a shape cast, that line segment takes the form of a chosen shape — a sphere, for example. Every scene query runs against a `Physics::World` object. For more information, see [PhysX World Programming Notes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-physx-world-programming-notes.md).

The methods below use scene queries to locate nearby objects.

**Topics**
+ [Raycast](raycast.md)
+ [Shapecast](shapecast.md)
+ [Overlap](shapecast.md)

**Note**
Scene queries can carry a performance cost.

### Raycast

Of all the scene queries, raycasts are the one you'll use most. Given a point, a direction, and a distance, a raycast query hands back the nearest collider the ray crossed.

**Example**
Only the pentagon is crossed by the raycast query.

Illustration: Raycast query example in PhysX world. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-scene-queries.md)).

Run a raycast query through the `WorldRequestBus`.

**Example RayCast Closest**

```
Physics::RayCastRequest request;
Physics::RayCastHit result;
WorldRequestBus::BroadcastResult(result, &WorldRequests::RayCast, request);
```

The multiple version also lets you collect every object the ray crosses.

**Example RayCast Multiple**

```
Physics::RayCastRequest request;
vector<Physics::RayCastHit> results;
WorldRequestBus::BroadcastResult(result, &WorldRequests::RayCastMultiple, request);
```

**Note**
How many hits a `RayCastMultiple` query gathers can be capped. Set the **RayCast Buffer Size** property in the **PhysX Configuration** window. For more information, see [World Configuration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-global.md#physx-configuration-global-world).

Properties of the `RayCastRequest` and `RayCastHit` objects are listed in the tables below.

**RayCastRequest Properties**

| Property | Description |
| --- | --- |
| `m_distance` | Maximum distance along the ray to test for intersections. |
| `m_start` | World space point where the ray starts. |
| `m_direction` | Direction to cast the ray. This vector must be normalised. |
| `m_collisionGroup` | Specifies which layers to test against. Use this to test only against specific layers. |
| `m_filterCallback` | Custom callback function provided by the game to filter our specific objects. |
| `m_queryType` | Include either static, dynamic objects, or both. |

**RayCastHit Properties**

| Property | Description |
| --- | --- |
| m_distance | Distance along the ray at which the hit was found. |
| m_position | Position in world space of the hit. |
| m_normal | Normal in world space of the hit surface. |
| `m_body` | Body that was hit. |
| m_shape | Shape on the body that was hit. |
| m_material | Shape on the body that was hit. |
