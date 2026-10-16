# Properties Table: Properties Table, Supported Types, Boolean Values (True, False), Numeric Values (Integer or Floating Point Numbers), Strings

<a id="source-properties-table"></a> <a id="source-properties-table-1"></a> <a id="source-supported-types"></a> <a id="source-boolean-values-true-false"></a> <a id="source-numeric-values-integer-or-floating-point-numbers"></a> <a id="source-strings"></a>

The `Properties` table sets up the editor interface used to tailor a script's behavior. Through it you can adjust numeric values, pick states, and switch flags on or off. It can even hand over a reference to entities that your script works with.

Whatever properties sit inside the `Properties` table are surfaced to the editor. Anything placed outside that table stays private and never appears in the editor.

The following example shows a properties table drawn from the **Controllable Chicken** sample level.

```
-- Example Properties Table 
local ChickenMannequinControllerSM =
{
    Properties =
    {
        MoveSpeed = { default = 3.0, description = "How fast the chicken moves.", suffix = " m/s" },
        RotationSpeed = { default = 360.0, description = "How fast (in degrees per second) the chicken can turn.", suffix = " deg/sec"},
        CameraFollowDistance = {default = 5.0, description = "Distance (in meters) from which camera follows character."},
        CameraFollowHeight = {default = 1.0, description = "Height (in meters) from which camera follows character."},
        CameraLerpSpeed = {default = 5.0, description = "Coefficient for how tightly camera follows character."},
        Camera = { default = EntityId() },
        InitialState = "Idle",
        DebugStateMachine = false,
    },
...
```

This yields the **Properties** user interface below inside Lumberyard Editor:

The kind of value you set as the default decides how the property is rendered in the editor user interface. You can refine that rendering further by listing extra attributes in table form. Every property type accepts a description field, which surfaces when you hover the pointer over the property name in the editor.

### Supported Types

This section covers the types a property may take.

### Boolean Values (True, False)

Boolean values appear in the following examples.

```
DebugMovement = false,
AllowMovement = { default = true, description = "Allow or restrict movement of the object." },
```

Within Lumberyard Editor, a check box stands in for a Boolean value.

### Numeric Values (Integer or Floating Point Numbers)

Numeric values appear in the following examples.

```
Count = 5,
Velocity = { default = 1.0, suffix = "m/s", description = "Initial Velocity Of The Object" },
Distance = { default = 5.0, min = 2.0, max = 10.0, step = 2.0, suffix = "m", description = "The Distance An Object Can Travel In Meters" },
```

Within Lumberyard Editor, a numeric value shows up as an edit field paired with increase/decrease arrows. With numeric values you can:
+ Supply a custom suffix that labels the units.
+ Fix minimum and maximum bounds.
+ Supply a step value (how far the value moves each time the user clicks the arrows on the right edge of the edit field).

### Strings

String values appear in the following examples.

```
DebugPrefix = "d_",
Name = { default = "Default Name", description = "The name of the entity" },
StartingState = { "Idle", description = "Specify the starting state. Valid starting states are Idle and Fidget" },
```

Within Lumberyard Editor, a text edit box stands in for a string value.
