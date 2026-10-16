# PhysicsComponentRequestBus: PhysicsComponentRequestBus, EnablePhysics, DisablePhysics, IsPhysicsEnabled, AddImpulse, AddAngularImpulse

<a id="source-physicscomponentrequestbus"></a> <a id="source-enablephysics"></a> <a id="source-disablephysics"></a> <a id="source-isphysicsenabled"></a> <a id="source-addimpulse"></a> <a id="source-addangularimpulse"></a>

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
