# Step 3: Write a New Component Mode: Manipulator action properties and registration lifecycle



A struct named `Action` is handed to you by the callback that the `LinearManipulator` provides. Details about the manipulator's present state are carried inside that struct.

1. To work out how far movement went along the axis, place a `.Dot` between the `LocalPositionOffset` and the manipulator's fixed axis. The result projects `LocalPositionOffset` onto the axis and yields the distance traveled.

```
   const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);
```

Three pieces make up the manipulator action. By specifying these properties you govern how each one alters your component.
   + **Fixed** – Holds data tied to the manipulator and fixed at creation time. Frequently this is the movement axis or plane.
   + **Start** – The manipulator's state at `MouseDown`.
   + **Current** – The manipulator's live state throughout a `MouseMove`.

1. With the `axisDisplacement` computed, feed that value in to set the current `PointMaxDistance`, which refreshes the component's state. The manipulator's `LocalTransform` also has to be updated, or the manipulator's on-screen representation won't move. Accomplish that by reading the action's `LocalPosition` and assigning the manipulator's `LocalTransform`.

```
   const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(0.1f, 0.0f, 0.0f));
   m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
```

1. Once the manipulator's `LocalTransform` is updated, flag its bounds as *dirty* so they get recomputed for intersection tests.

```
   m_pointMaxDistanceManipulator->SetBoundsDirty();
```

1. Add the code below to let the editor know you changed a property that the **Entity Inspector** must refresh. Skip this update and the component's properties in the **Entity Inspector** won't line up with the component's viewport appearance.

```
   AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
           &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
           AzToolsFramework::Refresh_Values);
```

1. Hook the manipulator up to the primary `ManipulatorManager`. That binds this manipulator to the main viewport.

```
   m_pointMaxDistanceManipulator->Register(AzToolsFramework::g_mainManipulatorManagerId);
```

1. When the manipulator is destroyed, it has to be unregistered from the `ManipulatorManager`. Handle that by placing this call inside your Component Mode destructor.

```
   EditorPointLightComponentMode::~EditorPointLightComponentMode()
   {
       m_pointMaxDistanceManipulator->Unregister();
   }
```

Prerequisites: [owning Step 3: Write a New Component Mode context](overview.md), [complete Component Mode workflow setup](overview.md).
