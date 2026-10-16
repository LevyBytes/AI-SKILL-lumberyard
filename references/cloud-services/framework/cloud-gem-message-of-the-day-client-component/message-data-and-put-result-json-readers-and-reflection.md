# CloudGemMessageOfTheDayClientComponent: MessageData and PUT result JSON readers and reflection



Save as `MessageReaders.cpp`. Use the [generated-client module set](../cloud-gem-message-of-the-day-service-api-generated-client/INDEX.md); its [`Client.h`](client-component-lifecycle.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#include "Client.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        bool MessageData::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
        {

            if (strcmp(key, "priority") == 0) return reader.Accept(priority);

            if (strcmp(key, "message") == 0) return reader.Accept(message);

            if (strcmp(key, "endTime") == 0) return reader.Accept(endTime);

            if (strcmp(key, "startTime") == 0) return reader.Accept(startTime);

            return reader.Ignore();
        }

        void MessageData::Reflect(AZ::ReflectContext* reflection)
        {
            AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

            if (serializeContext)
            {
                serializeContext->Class<MessageData>()
                ->Version(1);
            }

            AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
            if (behaviorContext)
            {
                behaviorContext->Class<MessageData>("CloudGemMessageOfTheDay_MessageData")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)

                ->Property("priority", BehaviorValueProperty(&MessageData::priority))

                ->Property("message", BehaviorValueProperty(&MessageData::message))

                ->Property("endTime", BehaviorValueProperty(&MessageData::endTime))

                ->Property("startTime", BehaviorValueProperty(&MessageData::startTime))

                ;
            }
        }

        bool PutAdminMessagesReturnType::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
        {
            return reader.Ignore();
        }

        void PutAdminMessagesReturnType::Reflect(AZ::ReflectContext* reflection)
        {
            AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

            if (serializeContext)
            {
                serializeContext->Class<PutAdminMessagesReturnType>()
                ->Version(1);
            }

            AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
            if (behaviorContext)
            {
                behaviorContext->Class<PutAdminMessagesReturnType>("CloudGemMessageOfTheDay_PutAdminMessagesReturnType")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)

                ;
            }
        }
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
