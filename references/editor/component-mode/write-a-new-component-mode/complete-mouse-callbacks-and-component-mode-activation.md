# Step 3: Write a New Component Mode: Complete mouse callbacks and Component Mode activation



**Example**

The snippet that follows overrides the `InstallLeftMouseDownCallback` and `InstallMouseMoveCallback` callbacks to reach the behavior you're after. It spells out the callback logic.

```
   struct SharedState
   {
       float m_startingPointMaxDistance = 0.0f;
   };
     
   auto sharedState = AZStd::make_shared<SharedState>();
   m_pointMaxDistanceManipulator->InstallLeftMouseDownCallback(
       [this, sharedState] (const AzToolsFramework::LinearManipulator::Action& /*action*/) mutable
   {
       float currentMaxDistance = 0.0f;
       EditorLightComponentRequestBus::EventResult(
           currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);
     
       sharedState->m_startingPointMaxDistance = currentMaxDistance;
   });
     
   m_pointMaxDistanceManipulator->InstallMouseMoveCallback(
       [this, sharedState](const AzToolsFramework::LinearManipulator::Action& action)
   {
       const AZ::VectorFloat axisDisplacement = action.LocalPositionOffset().Dot(action.m_fixed.m_axis);
     
       EditorLightComponentRequestBus::Event(
           GetEntityId(), &EditorLightComponentRequests::SetPointMaxDistance,
           (sharedState->m_startingPointMaxDistance + axisDisplacement).GetMax(AZ::VectorFloat(0.1f)));
     
       const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(AZ::VectorFloat(0.1f)));
       m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
       m_pointMaxDistanceManipulator->SetBoundsDirty();
     
       // ensure property grid values are refreshed
       AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
           &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
           AzToolsFramework::Refresh_Values);
   });
```

1. To watch a Component Mode work, return to `EditorPointLightComponent.h` and delete the comment lines you inserted earlier. Refer to [EditorPointLightComponent.cpp](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/delegate-component-mode.md#new-component-mode-example).

```
   #include "EditorPointLightComponentMode"
   
   ...
   
   m_componentModeDelegate.ConnectWithSingleComponentMode<
       EditorPointLightComponent, EditorPointLightComponentMode>(
           AZ::EntityComponentIdPair(GetEntityId(), GetId()), nullptr);
```

1. Save your file.

Prerequisites: [owning Step 3: Write a New Component Mode context](overview.md), [complete Component Mode workflow setup](overview.md).
