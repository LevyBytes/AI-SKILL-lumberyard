# Animation Editor Concepts and Terms: Animation Graph Nodes, About Parameters

<a id="source-animation-graph-nodes"></a> <a id="source-about-parameters"></a>

Within a state machine, the **Sources** category lets you add these nodes:
+ **Blend Tree**
+ **Entry**
+ **Exit Node**
+ **Hub**
+ **Motion**
+ **State Machine**
+ **Bind Pose**

Within a blend tree, you can add further nodes drawn from these six categories

1. **Sources**
   + **Float Constant**
   + **Parameters**
   + **Blend Tree**
   + **Entry**
   + **Motion Frame**
   + **Exit Node**
   + **Motion**
   + **State Machine**
   + **Bind Pose**

1. **Blending**
   + **Pose Subtract**
   + **Morph Target**
   + **Pose Mask**
   + **Blend N**
   + **Blend Two (Legacy)**
   + **Blend Space 2D**
   + **Blend Space 1D**
   + **Blend Two**

1. **Controllers**
   + **Transform**
   + **LookAt**
   + **TwoLink IK**
   + **AccumTransform**

1. **Logic**
   + **Pose Switch**
   + **Float Condition**
   + **Float Switch**
   + **Bool Logic**

1. **Math**
   + **Direction to Weight**
   + **Range Remapper**
   + **Vector3 Compose**
   + **Vector2 Compose**
   + **Vector4 Decompose**
   + **Vector4 Compose**
   + **Vector3 Math1**
   + **Vector3 Decompose**
   + **Smoothing**
   + **Float Math2**
   + **Vector2 Decompose**
   + **Vector3 Math2**
   + **Float Math1**

1. **Misc**
   + **Mirror Pose**

### About Parameters

**Contents**
+ [Adding Parameters to an Animation Graph](adding-parameters-to-an-animation-graph.md)
+ [Adding a Parameter Node to a Blend Tree](adding-parameters-to-an-animation-graph.md)

As you build your animation graph, parameters give you control over how the animations move between their various states.

A set of conditions can be attached to each transition. Those conditions establish the logical rules for the transition and govern how the animations blend with one another.

A set of parameters drives every transition condition. Your Lumberyard game setup feeds parameter values into the animation graph, and the actor responds to whatever parameters arrive. The game pushes the parameter values to the animation graph, which then reacts to those changes on its own. Among the values you might supply are speed, direction, weapon type, and the like.

You can wire this up in a game level by attaching an **Actor** and an **Animation** component to an entity through the **Entity Inspector**.

For more information, see [Animation Editor Components](../animation-editor-components.md).


Prerequisites: [owning Animation Editor Concepts and Terms context](about-animation-graphs.md).
