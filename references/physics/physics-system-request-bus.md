# PhysicsSystemRequestBus: PhysicsSystemRequestBus, RayCast

<a id="source-physicssystemrequestbus"></a> <a id="source-raycast"></a>

Handles requests directed at the physics system.

### RayCast

Sends out a ray and returns the list of things it hit.

**Syntax**

```
RayCastHit RayCast(const AZ::Vector3& begin, const AZ::Vector3& direction, float maxDistance, AZ::u32 maxHits, AZ::u32 query)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| begin | const AZ::Vector3& | Where the ray starts from |
| direction | const AZ::Vector3& | The heading along which the ray is cast |
| maxDistance | float | How far the ray is allowed to reach |
| maxHits | AZ::u32 | An upper bound on how many hits the search returns. |
| query | AZ::u32 | Which entity types are eligible to be hit. Refer to the PhysicalEntityTypes enum shown below. |

**Returns:** A `RayCastHit` struct. The code block below describes it.

**Return Type:** `PhysicsSystemRequests::RayCastHit`

**Default Return:** `RayCastHit()`

```
struct RayCastHit
{
   AZ_TYPE_INFO(RayCastHit, "{3D8FA68C-A145-44B4-BA18-F3405D83A9DF}");
   AZ_CLASS_ALLOCATOR(RayCastHit, AZ::SystemAllocator, 0);

   float m_distance = 0.0f;    // The distance from RayCast begin to the hit.
   AZ::Vector3 m_position;     // The position of the hit in world space.
   AZ::Vector3 m_normal;       // The normal of the surface hit.
   AZ::EntityId m_entityId;    // The ID of the AZ::Entity hit, or 
                               // AZ::InvalidEntityId if hit object is not an AZ::Entity.
};
```
