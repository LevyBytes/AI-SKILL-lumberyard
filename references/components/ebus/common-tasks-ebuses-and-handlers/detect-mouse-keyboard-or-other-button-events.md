# Common Tasks, EBuses, and Handlers

<a id="source-common-tasks-ebuses-and-handlers"></a> <a id="source-common-tasks-ebuses-and-handlers-1"></a> <a id="source-detect-mouse-keyboard-or-other-button-events"></a> <a id="source-detect-entity-or-component-readiness"></a> <a id="source-detect-when-a-member-joins-or-leaves-a-session"></a> <a id="source-get-and-set-physics-characteristics"></a> <a id="source-get-notifications-for-animation-events"></a> <a id="source-get-or-set-the-location-of-an-entity-in-the-world"></a> <a id="source-manually-play-animations"></a>

What follows are several routine game-programming jobs along with the EBuses and handlers you can lean on to build them.

### Detect Mouse, Keyboard, or Other Button Events

****

| --- |--- |
| Bus | AZ::InputEventNotificationBus |
| Events | OnPressed, OnHeld, OnReleased |
| File | InputEventBus.h |

Lean on these events to catch the moment a mouse, keyboard, or other button is pressed, held, or let go.

### Detect Entity or Component Readiness

****

| --- |--- |
| Bus | LmbrCentral::MeshComponentNotificationBus |
| Events | OnMeshCreated, OnMeshDestroyed |
| File | MeshComponentBus.h |

Visual data can still be loading even once an entity exists and its components are active. The `OnMeshCreated` event fires the instant the mesh has finished being built. That's handy when you need to reach the underlying `ICharacterInstance` and `ISkeletonAnim` members so you can drive animations. More broadly, it's a useful point to mark a component or entity as "alive" or game ready, however your application chooses to define that.

### Detect When a Member Joins or Leaves a Session

****

| --- |--- |
| Bus | GridMate::SessionEventBus |
| Events | OnMemberJoined, OnMemberLeaving |
| File | Session.h |

The `SessionEventBus` lets you catch a member joining or departing a network session. For documentation on this EBus, see [Reacting to Session Events](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-session-service-events.md) in the [Using Lumberyard Networking](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-intro.md).

### Get and Set Physics Characteristics

****

| --- |--- |
| Bus | LmbrCentral::PhysicsComponentRequestBus |
| Methods | AddImpulse, GetMass, SetMass, GetVelocity, SetVelocity, etc. |
| File | PhysicsComponentBus.h |

You'll find helpful methods on the `PhysicsComponentRequestBus` for reading or writing an object's physical traits, including mass, density, velocity, and water damping. To see how holding a pointer straight to the underlying handler improves access to functions such as `GetVelocity`, see [Direct Access to EBus Handlers](../direct-access-to-ebus-handlers/overview.md).

### Get Notifications for Animation Events

****

| --- |--- |
| Bus | LmbrCentral::CharacterAnimationNotificationBus |
| Event | OnAnimationEvent |
| File | CharacterAnimationBus.h |

When you've configured animations in the `.animevents` file through Geppetto, an `OnAnimationEvent` event fires for every animation event as the animation plays. Watch it to receive animation-event notifications. Whatever string you set for the animation event in Geppetto lives in the `LmbrCentral::AnimationEvent::m_animName` variable.

### Get or Set the Location of an Entity in the World

****

| --- |--- |
| Bus | AZ::TransformBus |
| Methods | GetWorldX, SetWorldX, GetWorldY, SetWorldY, etc. |
| File | TransformBus.h |

A wide range of helpful methods sits on the `TransformBus` for reading or writing the entity's place in the world, such as its xyz-axis positions. To see how a pointer aimed straight at the entity's transform sharpens access to functions such as `GetBasisY` (the entity's forward vector), see [Direct Access to EBus Handlers](../direct-access-to-ebus-handlers/overview.md).

### Manually Play Animations

****

| --- |--- |
| Bus | LmbrCentral::SkinnedMeshComponentRequestBus |
| Method | GetCharacterInstance |
| File | SkinnedMeshComponent.h |

For hand-driven animation, work through the `ISkeletonAnim` on the character instance. You pull the `ISkeletonAnim` out of the `ICharacterInstance` with `ICharacterInstance::GetISkeletonAnim()`.
