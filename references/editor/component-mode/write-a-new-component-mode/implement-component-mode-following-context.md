# Step 3: Write a New Component Mode: Implement Component Mode following context, Construction, Manipulator Setup

<a id="source-construction"></a> <a id="source-manipulator-setup"></a>

**Note**
Nearly all of this file's code concerns the manipulator. Although manipulators sit at a low level, they hand you a great deal of control.

### Construction

Most of the work happens inside the Component Mode constructor.

**To construct a Component Mode**

1. Open the `lumberyard_version\dev\Gems\LmbrCentral\Code\Source\Rendering` directory.

1. In a text editor, add a new file and call it `EditorPointLightComponentMode.cpp`.

1. Invoke the `EditorBaseComponentMode` constructor, passing the `Entity` and `ComponentId` together with the `componentType`.

```
   EditorPointLightComponentMode::EditorPointLightComponentMode(
       const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType)
       : EditorBaseComponentMode(entityComponentIdPair, componentType) // IMPORTANT
```

### Manipulator Setup

Now wire up the component's manipulator.

**To set up the manipulator**

1. Within the `EditorPointLightComponentMode.cpp` file, locate the `LinearManipulator` in the code.

1. Fetch the world transform of the entity hosting the component and hand that value to the manipulator's constructor. The manipulator needs a space to operate in, which for components is normally the entity transform. Should you prefer world-space operation, supply the identity transform instead.

```
   AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
   AZ::TransformBus::EventResult(
       worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);
   
   m_pointMaxDistanceManipulator = AzToolsFramework::LinearManipulator::MakeShared>(worldFromLocal);
```
**Note**

The `worldFromLocal` name signals the direction in which this transform moves a position. Given a point in the entity's local space, the transform carries it from local space into world space. That convention makes it easier to reason about the multiplication order of transforms and vectors when debugging. Because Lumberyard works in column major ordering, the matrix multiplication runs from right to left.
To illustrate, with a vector named `localPosition` and a transform named `worldFromLocal`, the product `worldFromLocal` * `localPosition` is ordered correctly because the two `local` identifiers sit beside each other. That product moves `localPosition` to where it belongs in world space.

1. (Optional) Attach the `EntityId` to the manipulator, which makes tracking undo and redo of manipulator operations on entities easier.

On every mouse move, the attached `EntityIds` are flagged as *dirty*. Once a manipulator action finishes, Lumberyard diffs the entity and component serialized state from before and after the event. A recorded undo step follows if the entity changed; otherwise the candidate undo action is discarded. Keep in mind this only captures the change the manipulator made to the serialized entity state. For other custom operations you want undoable, derive a fresh `UndoCommand` from `URSequencePoint`.

```
   m_pointMaxDistanceManipulator->AddEntityId(GetEntityId());
```

1. With `SetAxis`, hand it a vector expressed in the entity's local space. That vector sets the direction the `LinearManipulator` travels along in local space. Here the example picks the x-axis, but any other vector works too.

```
   m_pointMaxDistanceManipulator->SetAxis(AZ::Vector3::CreateAxisX());
```

1. Position the manipulator by querying the `EditorLightComponent`. Since no direct reference (pointer) to the component or entity is available, every exchange goes through EBuses.

```
   // From void EditorPointLightComponentMode::Refresh() 
   float currentMaxDistance = 0.0f;
   EditorLightComponentRequestBus::EventResult(
       currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);
```
**Note**
Relying on EBuses and `EntityIds` brings these benefits:
There's no need to bind a Component Mode to one particular component. Consider how the **Box Shape** and **PhysX Collider** components both want comparable editing features, like resizing an oriented bounding box's dimensions inside the viewport. Since the `EditorBoxShapeComponent.h` and `EditorPhysXColliderComponent.h` files both pull in the `BoxManipulatorRequestBus`, you get an interface that retrieves the shape or collider transform and reads or writes its dimensions. That lets a single `BoxComponentMode` serve both files.
You also sidestep the headaches of entities being torn down and rebuilt on each undo and redo. When an entity is altered while an undo action records, undoing it destroys the live entity and rebuilds it by restoring the entity's earlier saved state. Lifetime management grows trickier if a Component Mode holds a direct reference to the `EditorComponent` rather than merely an `EntityId`. Consequently, the `EditorComponent` you intend to edit has to publish the get and set actions you require on its request bus; without that, a Component Mode has no way to read or write the actions.

1. `SetLocalTransform` assigns the manipulator's transform, which defaults to the entity's own local space. Compute it by reading the present `PointMaxDistance` and shifting the manipulator handle that far along the x-axis.

Since the `ManipulatorView` carries no orientation in the example below, you can call `CreateTranslation` on the `Transform` class.

```
   // From void EditorPointLightComponentMode::Refresh()
   m_pointMaxDistanceManipulator->SetLocalTransform(
       AZ::Transform::CreateTranslation(AZ::Vector3::CreateAxisX() * currentMaxDistance));
```


Prerequisites: [owning Step 3: Write a New Component Mode context](overview.md), [complete Component Mode workflow setup](overview.md).
