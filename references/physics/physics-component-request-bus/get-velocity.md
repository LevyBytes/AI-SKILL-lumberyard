# PhysicsComponentRequestBus: GetVelocity, SetVelocity, GetAcceleration, GetAngularVelocity, SetAngularVelocity

<a id="source-getvelocity"></a> <a id="source-setvelocity"></a> <a id="source-getacceleration"></a> <a id="source-getangularvelocity"></a> <a id="source-setangularvelocity"></a>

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


Prerequisites: [owning PhysicsComponentRequestBus context](enable-physics.md).
