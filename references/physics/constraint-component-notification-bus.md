# ConstraintComponentNotificationBus: ConstraintComponentNotificationBus, OnConstraintEntitiesChanged, OnConstraintEnabled, OnConstraintDisabled

<a id="source-constraintcomponentnotificationbus"></a> <a id="source-onconstraintentitieschanged"></a> <a id="source-onconstraintenabled"></a> <a id="source-onconstraintdisabled"></a>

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
