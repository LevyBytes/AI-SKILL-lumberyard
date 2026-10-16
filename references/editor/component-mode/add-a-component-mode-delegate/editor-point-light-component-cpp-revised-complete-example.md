# Step 2: Add a ComponentModeDelegate: EditorPointLightComponent.cpp revised complete example



```
#include "LmbrCentral_precompiled.h"
#include "EditorPointLightComponent.h"
// BEGIN ADD
// #include "EditorPointLightComponentMode.h"
// END ADD
 
#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/Serialization/EditContext.h>
#include <AzCore/RTTI/BehaviorContext.h>
 
namespace LmbrCentral
{
    void EditorPointLightComponent::Reflect(AZ::ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
        {
            serializeContext->Class<EditorPointLightComponent, EditorLightComponent>()
                ->Version(1)
                // BEGIN ADD
                ->Field("ComponentMode", &EditorPointLightComponent::m_componentModeDelegate)
                // END ADD
                ;
 
            if (AZ::EditContext* editContext = serializeContext->GetEditContext())
            {
                editContext->Class<EditorPointLightComponent>(
                    "Point Light", "The Point Light component allows an entity to create a point of light")
                    ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                        ->Attribute(AZ::Edit::Attributes::Category, "Rendering")
                        ->Attribute(AZ::Edit::Attributes::Icon, "Editor/Icons/Components/PointLight.png")
                        ->Attribute(AZ::Edit::Attributes::ViewportIcon, "Editor/Icons/Components/Viewport/PointLight.png")
                        ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game", 0x232b318c))
                        ->Attribute(AZ::Edit::Attributes::AutoExpand, true)
                        ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
                        ->Attribute(AZ::Edit::Attributes::HelpPageURL, "https://docs.aws.amazon.com/lumberyard/latest/userguide/component-point-light.html")
                    // BEGIN ADD
                    ->DataElement(AZ::Edit::UIHandlers::Default, &EditorPointLightComponent::m_componentModeDelegate, "Component Mode", "Point Light Component Mode")
                        ->Attribute(AZ::Edit::Attributes::Visibility, AZ::Edit::PropertyVisibility::ShowChildrenOnly)
                    // END ADD
                        ;
            }
        }
        
        if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
        {
            behaviorContext->Class<EditorPointLightComponent>()->RequestBus("EditorPointLightComponentBus");
        }
    }
 
    void EditorPointLightComponent::Init()
    {
        SetLightType(EditorLightConfiguration::LightType::Point);
        EditorLightComponent::Init();
    }
 
    // BEGIN ADD
    void EditorPointLightComponent::Activate()
    {
        EditorLightComponent::Activate();
        // m_componentModeDelegate.ConnectWithSingleComponentMode <
        //    EditorPointLightComponent, EditorPointLightComponentMode>(
        //        AZ::EntityComponentIdPair(GetEntityId(), GetId()), nullptr);
    }

    void EditorPointLightComponent::Deactivate()
    {
        // m_componentModeDelegate.Disconnect();
        EditorLightComponent::Deactivate();
    }
    // END ADD
} // namespace LmbrCentral
```


Prerequisites: [owning Step 2: Add a ComponentModeDelegate context](before.md), [complete Component Mode workflow setup](before.md).
