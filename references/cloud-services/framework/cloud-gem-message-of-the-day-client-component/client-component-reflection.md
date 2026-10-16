# CloudGemMessageOfTheDayClientComponent: Client component reflection



Save as `Reflection.cpp`. Use the [generated-client module set](../cloud-gem-message-of-the-day-service-api-generated-client/INDEX.md); its [`Client.h`](client-component-lifecycle.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```
#include "Client.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        void CloudGemMessageOfTheDayClientComponent::Reflect(AZ::ReflectContext* reflection)
        {
            MessageData::Reflect(reflection);
            PutAdminMessagesReturnType::Reflect(reflection);
            DetailedMessageData::Reflect(reflection);
            DetailedMessageList::Reflect(reflection);

            AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);
            if (serializeContext)
            {
                // we must include any fields we want to expose to the editor or lua in the serialize context
                serializeContext->Class<CloudGemMessageOfTheDayClientComponent>()
                ->Version(1);

                AZ::EditContext* editContext = serializeContext->GetEditContext();
                if (editContext)
                {
                    editContext->Class<CloudGemMessageOfTheDayClientComponent>("CloudGemMessageOfTheDayClientComponent", "CloudGemMessageOfTheDay Component")
                    ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                    ->Attribute(AZ::Edit::Attributes::Category, "Cloud Canvas Gems")
                    ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game"));
                }
            }

            AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
            if (behaviorContext)
            {
                behaviorContext->EBus<CloudGemMessageOfTheDayRequestBus>("CloudGemMessageOfTheDayRequestBus")
                // one of these for each function
                ->Event("PutAdminMessages", &CloudGemMessageOfTheDayRequestBus::Events::PutAdminMessages)
                ->Event("GetAdminMessages", &CloudGemMessageOfTheDayRequestBus::Events::GetAdminMessages)
                ;
                behaviorContext->EBus<CloudGemMessageOfTheDayNotificationBus>("CloudGemMessageOfTheDayNotificationBus")
                ->Handler<BehaviorCloudGemMessageOfTheDayNotificationBusHandler>()
                ;
            }
        }
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
