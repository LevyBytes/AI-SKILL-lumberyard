# ConstraintComponentRequestBus

<a id="source-constraintcomponentrequestbus"></a> <a id="source-setconstraintentities"></a> <a id="source-setconstraintentitieswithpartids"></a> <a id="source-enableconstraint"></a> <a id="source-disableconstraint"></a>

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
