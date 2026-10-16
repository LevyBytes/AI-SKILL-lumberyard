# PhysicsComponentRequestBus: GetAngularAcceleration, GetMass

<a id="source-getangularacceleration"></a> <a id="source-getmass"></a>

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


Prerequisites: [owning PhysicsComponentRequestBus context](enable-physics.md).
