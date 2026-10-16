# PhysicsComponentNotificationBus: PhysicsComponentNotificationBus, OnPhysicsEnabled, OnPhysicsDisabled, OnCollision

<a id="source-physicscomponentnotificationbus"></a> <a id="source-onphysicsenabled"></a> <a id="source-onphysicsdisabled"></a> <a id="source-oncollision"></a>

Events raised both by a Physics component and by the Physics system travel over this bus.

### OnPhysicsEnabled

Fires once an entity starts participating in the physics simulation. Should the entity already be active when a handler connects to the bus, `OnPhysicsEnabled`() is dispatched right away.

**Note**
When physics is on, `OnPhysicsEnabled` fires the moment you connect to the bus.

**Syntax**

```
void OnPhysicsEnabled()
```

### OnPhysicsDisabled

Fires once an entity stops participating in the physics simulation.

**Syntax**

```
void OnPhysicsDisabled()
```

### OnCollision

Fires once an entity runs into another entity.

**Syntax**

```
void OnCollision(const Collision& collision)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| collision | Collision | Contains information about the collision that occurred. See the following Collision struct. |

```
struct Collision
        {
            AZ_TYPE_INFO(Collision, "{33756BD4-24D4-4DAE-A849-537114D52F7D}");
            AZ_CLASS_ALLOCATOR(Collision, AZ::SystemAllocator, 0);

            AZ::EntityId m_entity;        // ID of other entity involved in event
            AZ::Vector3 m_position;       // Contact point in world coordinates
            AZ::Vector3 m_normal;         // Normal to the collision
            float m_impulse;              // Impulse applied by the collision resolver
            AZ::Vector3 m_velocityA;      // Velocities of the first entity involved in the collision
            AZ::Vector3 m_velocityB;      // Velocities of the second entity involved in the collision
            float m_massA;                // Masses of the first entity involved in the collision
            float m_massB;                // Masses of the second entity involved in the collision
        };
```
