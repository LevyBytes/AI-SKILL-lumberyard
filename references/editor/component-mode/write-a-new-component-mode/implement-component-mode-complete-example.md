# Step 3: Write a New Component Mode: Implement Component Mode complete example



```
#include "LmbrCentral_precompiled.h"
#include "EditorPointLightComponentMode.h"
 
#include <AzCore/Component/TransformBus.h>
#include <AzToolsFramework/Manipulators/LinearManipulator.h>
#include <AzToolsFramework/Manipulators/ManipulatorManager.h>
 
#include <LmbrCentral/Rendering/EditorLightComponentBus.h>
 
namespace LmbrCentral
{
    EditorPointLightComponentMode::EditorPointLightComponentMode(
        const AZ::EntityComponentIdPair& entityComponentIdPair, AZ::Uuid componentType)
        : EditorBaseComponentMode(entityComponentIdPair, componentType)
    {
        AZ::Transform worldFromLocal = AZ::Transform::CreateIdentity();
        AZ::TransformBus::EventResult(
            worldFromLocal, GetEntityId(), &AZ::TransformInterface::GetWorldTM);
 
        m_pointMaxDistanceManipulator = AzToolsFramework::LinearManipulator::MakeShared>(worldFromLocal);
        m_pointMaxDistanceManipulator->AddEntityId(GetEntityId());
        m_pointMaxDistanceManipulator->SetAxis(AZ::Vector3::CreateAxisX());
 
        Refresh();
 
        const AZ::Color manipulatorColor(0.3f, 0.3f, 0.3f, 1.0f);
        const float manipulatorSize = 0.05f;
 
        AzToolsFramework::ManipulatorViews views;
        views.emplace_back(AzToolsFramework::CreateManipulatorViewQuadBillboard(manipulatorColor, manipulatorSize));
        m_pointMaxDistanceManipulator->SetViews(AZStd::move(views));
 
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
 
            const AZ::Vector3 localPosition = action.LocalPosition().GetMax(AZ::Vector3(0.1f, 0.0f, 0.0f));
            m_pointMaxDistanceManipulator->SetLocalTransform(AZ::Transform::CreateTranslation(localPosition));
            m_pointMaxDistanceManipulator->SetBoundsDirty();
 
            // ensure property grid values are refreshed
            AzToolsFramework::ToolsApplicationNotificationBus::Broadcast(
                &AzToolsFramework::ToolsApplicationNotificationBus::Events::InvalidatePropertyDisplay,
                AzToolsFramework::Refresh_Values);
        });
 
        m_pointMaxDistanceManipulator->Register(AzToolsFramework::g_mainManipulatorManagerId);
    }
 
    EditorPointLightComponentMode::~EditorPointLightComponentMode()
    {
        m_pointMaxDistanceManipulator->Unregister();
    }
 
    void EditorPointLightComponentMode::Refresh()
    {
        float currentMaxDistance = 0.0f;
        EditorLightComponentRequestBus::EventResult(
            currentMaxDistance, GetEntityId(), &EditorLightComponentRequests::GetPointMaxDistance);
 
        m_pointMaxDistanceManipulator->SetLocalTransform(
            AZ::Transform::CreateTranslation(AZ::Vector3::CreateAxisX() * currentMaxDistance));
    }
} // namespace LmbrCentral
```

Prerequisites: [owning Step 3: Write a New Component Mode context](overview.md), [complete Component Mode workflow setup](overview.md).
