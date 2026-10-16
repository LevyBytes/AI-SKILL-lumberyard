# Step 3: Write a New Component Mode: Manipulator Callbacks

<a id="source-manipulator-callbacks"></a>

Next, define how the manipulator reacts as you handle it within the viewport.

**To set up manipulator callbacks**

1. Inside the `EditorPointLightComponentMode.cpp` file, add the code below to set up a bit of shared state that all the callbacks can reach.

```
   struct SharedState
   {
       float m_startingPointMaxDistance = 0.0f;
   };
     
   auto sharedState = AZStd::make_shared<SharedState>();
```
**Note**
A member could be added to `EditorPointLightComponentMode` and referenced from each lambda expression. Yet since only the lambda expressions touch this state, hold its scope as tight as you can.

1. Apply `AZStd::shared_ptr` so the lambda expressions grab the pointer by value. Doing so makes the lambda expressions own the shared state and genuinely close over it, much like a JavaScript closure.

```
   m_pointMaxDistanceManipulator->InstallLeftMouseDownCallback(
       [this, sharedState] (const AzToolsFramework::LinearManipulator::Action& /*action*/) mutable
   {
       float currentMaxDistance = 0.0f;
       EditorLightComponentRequestBus::EventResult(
           currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);
     
       sharedState->m_startingPointMaxDistance = currentMaxDistance;
   });
```

1. Tap into the data held within `EditorPointLightComponentMode`. That grants access to the `EntityId` once it captures the `this` pointer.

```
   m_pointMaxDistanceManipulator->InstallMouseMoveCallback(
       [this, sharedState](const AzToolsFramework::LinearManipulator::Action& action)
   {
       const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);
     
       EditorLightComponentRequestBus::Event(
           GetEntityId(), &EditorLightComponentRequests::SetPointMaxDistance,
           (sharedState->m_startingPointMaxDistance + axisDisplacement).GetMax(AZ::VectorFloat(0.1f)));
     
       const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(0.1f, 0.0f, 0.0f));
       m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
       m_pointMaxDistanceManipulator->SetBoundsDirty();
     
       // ensure property grid values are refreshed
       AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
           &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
           AzToolsFramework::Refresh_Values);
   });
```


Prerequisites: [owning Step 3: Write a New Component Mode context](overview.md), [complete Component Mode workflow setup](overview.md).
