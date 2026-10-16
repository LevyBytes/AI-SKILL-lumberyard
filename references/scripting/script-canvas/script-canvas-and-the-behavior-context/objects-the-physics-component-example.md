# Script Canvas and the Behavior Context: Objects: The PhysicsComponent Example

<a id="source-objects-the-physicscomponent-example"></a>

Objects reflected to the behavior context become available in Script Canvas as well, surfacing there in the form of variables.

While the Light component supplies no objects, the `PhysicsComponent` shows what a behavior-context-reflected object looks like. Reflected there, the `Collision` class becomes a behavior context object you can reach through variables in Script Canvas. The source code below can be found in the file `dev\Gems\LmbrCentral\Code\Source\Physics\PhysicsComponent.cpp`.

```
using Collision = PhysicsComponentNotifications::Collision;
// Information about a collision event
behaviorContext->Class<Collision>()
    ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)
    ->Property("entity", BehaviorValueProperty(&Collision::m_entity))
    ->Property("position", BehaviorValueProperty(&Collision::m_position))
    ->Property("normal", BehaviorValueProperty(&Collision::m_normal))
    ->Property("impulse", BehaviorValueProperty(&Collision::m_impulse))
    ->Property("velocities", BehaviorValueGetter(&Collision::m_velocities), nullptr)
    ->Property("masses", BehaviorValueGetter(&Collision::m_masses), nullptr)
    ->Property("surfaces", BehaviorValueGetter(&Collision::m_surfaces), nullptr)
     ;
```

**Note**
Throughout the Script Canvas preview release, a property has to supply both a getter and a setter to be reachable on a Script Canvas node. Containers such as vectors aren't supported yet, which is why velocities, masses, and surfaces provide no setter.

Most object variables come to be set as the result of an event. With the `Collision` example above, the `Collision` variable is the value the `OnCollision` event returns.

Illustration: Collision variable ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).

The graph below can be used to set the collision variable:

Illustration: Setting the Collision variable ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).


Prerequisites: [owning Script Canvas and the Behavior Context context](overview.md).
