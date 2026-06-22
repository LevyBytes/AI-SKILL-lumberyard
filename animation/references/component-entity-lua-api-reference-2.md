# Component Entity Lua Api Reference (part 2)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### SetPositionEntity

Names the entity whose position the audio listener follows.

**Syntax**

```
void SetPositionEntity(const AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | The ID of the entity. |

### SetFullTransformEntity

Amounts to calling `SetRotationEntity` and `SetPositionEntity` on a single entity at once.

**Syntax**

```
void SetFullTransformEntity(const AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | The ID of the entity. |

### AudioRtpcComponentRequestBus

Messages handled through this EBus interface are serviced by `AudioRtpcComponent` instances. RTPC is short for Real-Time Parameter Control. The game uses the `AudioRtpcComponent` to set parameters within the audio engine. See `AudioRtpcComponent.cpp` for details.

### SetValue

Assigns an RTPC value to the RTPC name that was serialized with the component.

**Syntax**

```
void SetValue(float value)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The RTPC value to set. |

### SetRtpcValue

Use this to spell out an RTPC name and value by hand at run time for scripting.

**Syntax**

```
void SetRtpcValue(const char* rtpcName, float value)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| rtpcName | char | Specifies an RTPC name to use. |
| value | float | Specifies a value for the RTPC name supplied. |

### AudioSwitchComponentRequestBus

Messages handled through this EBus interface are serviced by `AudioSwitchComponent` instances. A `Switch` is an object that holds one `State` at a time, though its `State` value can be swapped at run time. For instance, a `Switch called` `SurfaceMaterial` could carry states like 'Grass', 'Snow', 'Metal', or 'Wood'. See `AudioSwitchComponent.h` for details.

### SetState

Assigns the state name on the switch that's assigned by default.

**Syntax**

```
void SetState(const char* stateName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| stateName | char | Specifies the name of the state to set. |

### SetSwitchState

Puts the given switch into the given state.

**Syntax**

```
void SetSwitchState(const char* switchName, const char* stateName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| switchName | char | The name of the switch to set. |
| stateName | char | The name of the state to set on the specified switch. |

### AudioTriggerComponentRequestBus

Messages handled through this EBus interface are serviced by `AudioTriggerComponent` instances. The `AudioTriggerComponent` lets you run, halt, and steer ATL triggers. You can serialize the trigger's name with the component or spell the name out by hand at run time for scripting. An entity allows only one `AudioTriggerComponent`, yet the interface can fire several ATL triggers.

### Play

Runs the play trigger whenever the play trigger has been set.

**Syntax**

```
void Play()
```

### Stop

Runs the stop trigger when one is set; if not, it halts the play trigger.

**Syntax**

```
void Stop()
```

### ExecuteTrigger

Runs the given ATL trigger.

**Syntax**

```
void ExecuteTrigger(const char* triggerName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerName | char | Specifies the name of the trigger to execute. |

### KillTrigger

Ends the given ATL Trigger.

**Syntax**

```
void KillTrigger(const char* triggerName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerName | char | Specifies the name of the trigger to remove. |

### KillAllTriggers

Forces every trigger currently running on the proxy beneath to be removed.

**Syntax**

```
void KillAllTriggers()
```

### SetMovesWithEntity

States whether the trigger should move along as the entity moves.

**Syntax**

```
void SetMovesWithEntity(bool shouldTrackEntity)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| shouldTrackEntity | bool | Specify true to have the trigger track the entity. Specify false to have the trigger not track the entity. |

### AudioTriggerComponentNotificationBus

Messages sent by `AudioTriggerComponent` instances are handled through this EBus interface.

### OnTriggerFinished

Reports that a trigger instance has wrapped up.

**Syntax**

```
void OnTriggerFinished(const Audio::TAudioControlID triggerID)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerID | Audio::TAudioControlID | The ID of the trigger. |

### FloatGameplayNotificationBus (AZ::GameplayNotificationBus<float>)

This take on the `GameplayNotificationBus` EBus interface deals with float-based gameplay notifications.

### OnGameplayEventAction

Event sent whenever the given `GameplayEventAction` has taken place.

### OnGameplayEventFailed

Event sent whenever the given `GameplayEventAction` has failed.

### Vector3GameplayNotificationBus

This take on the `GameplayNotificationBus` EBus interface deals with Vector3-based gameplay notifications.

### OnGameplayEventAction

Event sent whenever the given `GameplayEventAction` has taken place.

### OnGameplayEventFailed

Event sent whenever the given `GameplayEventAction` has failed.

### StringGameplayNotificationBus (AZ::GameplayNotificationBus<const AZStd:wq::string>)

This take on the `GameplayNotificationBus` EBus interface deals with string-based gameplay notifications.

### OnGameplayEventAction

Event sent whenever the given `GameplayEventAction` has taken place.

### OnGameplayEventFailed

Event sent whenever the given `GameplayEventAction` has failed.

### EntityIdGameplayNotificationBus (AZ::GameplayNotificationBus<AZ::EntityId>)

This EBus interface deals with `EntityId`-based gameplay notifications. It's a specialization of the `GameplayNotificationBus`.

### OnGameplayEventAction

Event sent whenever the given `GameplayEventAction` has taken place.

### OnGameplayEventFailed

Event sent whenever the given `GameplayEventAction` has failed.

### CryCharacterPhysicsRequestBus

Messages handled through this EBus interface are serviced by Cry character physics.

### Move

Asks the Living Entity to move.

**Syntax**

```
void Move(const AZ::Vector3& velocity, int jump)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| velocity | AZ::Vector3 | Requested velocity (direction and magnitude). |
| jump | int | Controls how the value for the velocity parameter is applied within a Living Entity. To change the velocity to the new value, specify 1. To add the value to the current velocity, specify 2. |

### ConstraintComponentRequestBus

Messages handled through this EBus interface are serviced by instances of the Constraint component. A Constraint component makes it possible to set up a physics constraint between two entities, or between an entity and a point in the world. Each entity involved needs a component that supplies the physics service.

### SetConstraintEntities

Names the entity that owns the constraint along with the constraint's target.

**Syntax**

```
void SetConstraintEntities(const AZ::EntityId& owningEntity, const AZ::EntityId& targetEntity)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| owningEntity | AZ::EntityId | Specifies the ID of the entity that owns the constraint. |
| targetEntity | AZ::EntityId | Specifies the ID of the entity that is the target of the constraint. The target is invalid if constrained to world space. |

### SetConstraintEntitiesWithPartIds

Names the constraint's owning entity, its target, plus the animation part IDs — the bone IDs — that the constraint binds to.

**Syntax**

```
void SetConstraintEntitiesWithPartIds(const AZ::EntityId& owningEntity, int ownerPartId, const AZ::EntityId& targetEntity, int targetPartId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| owningEntity | AZ::EntityId | Specifies the ID of the entity that owns the constraint. |
| ownerPartId | int | Specifies the ID of the owner part (the bone ID) for the constraint. |
| targetEntity | AZ::EntityId | Specifies the ID of the entity that is the target of the constraint. |
| targetPartId | int | Specifies the ID of the target part (the bone ID) for the constraint. |

### EnableConstraint

Turns on every constraint on the current entity.

**Syntax**

```
void EnableConstraint()
```

### DisableConstraint

Turns off every constraint on the current entity.

**Syntax**

```
void DisableConstraint()
```

### ConstraintComponentNotificationBus

Messages dispatched by the Constraint component are handled through this EBus interface.

### OnConstraintEntitiesChanged

Whenever the owner or the target of the constraint is swapped out, this event fires. A world-space constraint leaves the target invalid.

**Note**
This event fires on `partId` value changes as well.

**Syntax**

```
void OnConstraintEntitiesChanged(const AZ::EntityId& oldOwner, const AZ::EntityId& oldTarget, const AZ::EntityId& newOwner, const AZ::EntityId& newTarget)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| oldOwner | AZ::EntityId | Specifies the ID of the entity that owned the constraint. |
| oldTarget | AZ::EntityId | Specifies the ID of the entity that was the target of the constraint. |
| newOwner | AZ::EntityId | Specifies the ID of the entity that is the new owner of the constraint. |
| newTarget | AZ::EntityId | Specifies the ID of the entity that is the new target of the constraint. |

### OnConstraintEnabled

Fires once constraints have been turned on for the current entity.

**Syntax**

```
void OnConstraintEnabled()
```

### OnConstraintDisabled

Fires once a constraint has been turned off.

**Syntax**

```
void OnConstraintDisabled()
```

### PhysicsComponentRequestBus

Messages handled through this EBus interface are serviced by the in-game Physics component.

### EnablePhysics

Brings the entity into the physics simulation as a participant.

**Syntax**

```
void EnablePhysics()
```

### DisablePhysics

Removes the entity from taking part in the physics simulation

**Syntax**

```
void DisablePhysics()
```

### IsPhysicsEnabled

Tests whether physics is on for the current entity.

**Syntax**

```
bool IsPhysicsEnabled()
```

**Returns:** `true` if physics are enabled; `false` otherwise.

**Return Type:** `bool`

**Default Return:** `false`

### AddImpulse

Applies the given impulse to the entity.

**Syntax**

```
void AddImpulse(const AZ::Vector3& impulse)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| impulse | AZ::Vector3 | Vector of the impulse. |

### AddAngularImpulse

Applies an angular impulse to the entity.

**Syntax**

```
void AddAngularImpulse(const AZ::Vector3& /*impulse*/, const AZ::Vector3& worldSpacePivot)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| impulse | AZ::Vector3 | Vector of the impulse. |
| worldSpacePivot | AZ::Vector3 | Vector of the world space pivot to apply to the entity. |

### GetVelocity

Reads back the entity's velocity.

**Syntax**

```
AZ::Vector3 GetVelocity()
```

**Returns:** The velocity of the entity.

**Return Type:** `AZ::Vector3`

**Default Return:** `AZ::Vector3::CreateZero`()

### SetVelocity

Assigns the entity's velocity.

**Syntax**

```
void SetVelocity(const AZ::Vector3& velocity)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| velocity | AZ::Vector3 | Specifies the velocity to set. |

### GetAcceleration

Reads back the entity's linear acceleration.

**Syntax**

```
AZ::Vector3 GetAcceleration()
```

**Returns:** A vector containing the linear acceleration of the entity.

**Return Type:** `AZ::Vector3`

**Default Return:** `AZ::Vector3::CreateZero`()

### GetAngularVelocity

Reads back the entity's angular velocity.

**Syntax**

```
AZ::Vector3 GetAngularVelocity()
```

**Returns:** A vector containing the angular velocity of the entity.

**Return Type:** `AZ::Vector3`

**Default Return:** `AZ::Vector3::CreateZero`()

### SetAngularVelocity

Sets the entity's angular velocity to the given amount.

**Syntax**

```
void SetAngularVelocity(const AZ::Vector3& angularVelocity)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| angularVelocity | AZ::Vector3 | The angular velocity to set. |

### GetAngularAcceleration

Reads back the entity's angular acceleration

**Syntax**

```
AZ::Vector3 GetAngularAcceleration()
```

**Returns:** A vector containing the angular acceleration of the entity.

**Return Type:** `AZ::Vector3`

**Default Return:** `AZ::Vector3::CreateZero`()

### GetMass

Reads back the entity's mass.

**Syntax**

```
float GetMass()
```

**Returns:** The mass of the entity.

**Return Type:** `float`

**Default Return:** `0.0f`

### PhysicsComponentNotificationBus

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
        }
```

### PhysicsSystemRequestBus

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

### RagdollPhysicsRequestBus

Carries the messages handled by the Cry character physics ragdoll behavior.

### EnterRagdoll

Switches an entity that has a skinned mesh component away from its present physics and over to ragdoll physics.

**Syntax**

```
void EnterRagdoll()
```

### ExitRagdoll

Turns the ragdoll component off and brings the entity's physics component back online.

**Syntax**

```
void ExitRagdoll()
```

### DecalComponentRequestBus

The messages routed through this EBus interface are handled by the Decal component.

### SetVisibility

Sets whether the decal is shown.

**Syntax**

```
void SetVisibility(bool visible)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| visible | bool | Pass true to show the decal, or false to conceal it. |

### Show

Reveals the decal.

**Syntax**

```
void Show()
```

### Hide

Conceals the decal.

**Syntax**

```
void Hide()
```

### LensFlareComponentRequestBus

This EBus interface deals with messages handled by the Lens Flare component.

### SetLensFlareState

Drives the state of the lens flare.

**Syntax**

```
void SetLensFlareState(State state)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| state | State | Pass On to switch the lens flare on; pass Off to switch it off. |

### TurnOnLensFlare

Switches the lens flare on.

**Syntax**

```
void TurnOnLensFlare()
```

### TurnOffLensFlare

Switches the lens flare off.

**Syntax**

```
void TurnOffLensFlare()
```

### ToggleLensFlare

Flips the lens flare between on and off.

**Syntax**

```
void ToggleLensFlare()
```

### LensFlareComponentNotificationBus

The events sent out by the Lens Flare component travel over this EBus interface.

### LensFlareTurnedOn

Signals that the lens flare is now on.

**Syntax**

```
void LensFlareTurnedOn()
```

### LensFlareTurnedOff

Signals that the lens flare is now off.

**Syntax**

```
void LensFlareTurnedOff()
```

### LightComponentRequestBus

Messages handled by the light component are routed through this EBus interface.

### SetLightState

Drives the state of the light.

**Syntax**

```
void SetLightState(State state)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| state | State | Pass On to switch the light on; pass Off to switch it off. |

### TurnOnLight

Switches the light on.

**Syntax**

```
void TurnOnLight()
```

### TurnOffLight

Switches the light off.

**Syntax**

```
void TurnOffLight()
```

### ToggleLight

Flips the light between on and off.

**Syntax**

```
void ToggleLight()
```

### LightComponentNotificationBus

Notifications coming from the light component.

### LightTurnedOn

Dispatched once a light component switches on.

**Syntax**

```
void LightTurnedOn()
```

### LightTurnedOff

Dispatched once a light component switches off.

**Syntax**

```
void LightTurnedOff()
```

### ParticleComponentRequestBus

Exposes the particle component for use.

### SetVisibility

Sets whether the particle component is shown.

**Syntax**

```
void SetVisibility(bool visible)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| visible | bool | Pass true to show the particle component; false to conceal it. |

### Show

Reveals the particle component.

**Syntax**

```
void Show()
```

### Hide

Conceals the particle component.

**Syntax**

```
void Hide()
```

### SetupEmitter

Configures an effect emitter using the given name and settings.

**Syntax**

```
void SetupEmitter(const AZStd::string& emitterName, const ParticleEmitterSettings& settings)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| emitterName | const AZStd::string& | What to name the emitter being configured. |
| settings | const ParticleEmitterSettings& | Holds the particle emitter settings. Further detail lives in ParticleComponent.cpp. |

### SimpleStateComponentRequestBus

The messages handled by the Simple State component flow through this EBus interface. The Simple State component supplies a lightweight state machine. A state carries a name plus any number of entities, which switch on as the state is entered and switch off as it is exited.

### SetState

Makes the given state active

**Syntax**

```
void SetState(const char* stateName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| stateName | char | What the state is named. |

### SetStateByIndex

Activates a state by its 0-based index.

**Syntax**

```
void SetStateByIndex(AZ::u32 stateIndex)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| stateIndex | AZ::u32 | The state's 0-based index. |

### SetToNextState

Moves forward to the following state. Should the following state be null, the first state takes over.

**Syntax**

```
void SetToNextState()
```

### SetToPreviousState

Moves back to the preceding state. Should the preceding state be null, the final state takes over.

**Syntax**

```
void SetToPreviousState()
```

### SetToFirstState

Activates the first state.

**Syntax**

```
void SetToFirstState()
```

### SetToLastState

Activates the last state.

**Syntax**

```
void SetToLastState()
```

### GetNumStates

Returns how many states there are.

**Syntax**

```
AZ::u32 GetNumStates()
```
