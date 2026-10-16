# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Client component declaration, initialization and activation

<a id="source-generated-game-client-code-example-part-2"></a>

Save as `Client.h`. Use the [generated-client module set](../cloud-gem-message-of-the-day-service-api-generated-client/INDEX.md); its [`Response.h`](../cloud-gem-message-of-the-day-service-api-generated-client/default-response-handler.md) dependency must be available. Keep the entity, component and any custom response handler alive until outstanding jobs finish. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "Response.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        class CloudGemMessageOfTheDayClientComponent
        : public AZ::Component
        , public CloudGemMessageOfTheDayRequestBus::Handler
        {
            public:
            AZ_COMPONENT(CloudGemMessageOfTheDayClientComponent, LmbrAWS_CodeGen_Component_UUID);
            virtual ~CloudGemMessageOfTheDayClientComponent() = default;

            AZStd::scoped_ptr<CloudGemMessageOfTheDayResponseHandler> m_defaultResponseHandler;

            void Init() override
            {
                m_defaultResponseHandler.reset(new CloudGemMessageOfTheDayResponseHandler());
                CloudGemMessageOfTheDay::ServiceAPI::Configure();
            }

            void Activate() override
            {
                CloudGemMessageOfTheDayRequestBus::Handler::BusConnect(m_entity->GetId());
            }


            void Deactivate() override
            {
                CloudGemMessageOfTheDayRequestBus::Handler::BusDisconnect();
            }




            static void Reflect(AZ::ReflectContext* reflection);
            void PutAdminMessages(const AZStd::string& msg_id, const MessageData& msg,
            CloudGemMessageOfTheDayResponseHandler* responseHandler) override;
            void GetAdminMessages(const int& index, const int& count, const AZStd::string& filter,
            CloudGemMessageOfTheDayResponseHandler* responseHandler) override;
        };
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
