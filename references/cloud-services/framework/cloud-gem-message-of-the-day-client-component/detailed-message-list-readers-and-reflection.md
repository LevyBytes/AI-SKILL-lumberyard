# CloudGemMessageOfTheDayClientComponent: DetailedMessageData and list readers/reflection and namespace closure



Save as `DetailedReaders.cpp`. Use the [generated-client module set](../cloud-gem-message-of-the-day-service-api-generated-client/INDEX.md); its [`Client.h`](client-component-lifecycle.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#include "Client.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        bool DetailedMessageData::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
        {
            if (strcmp(key, "priority") == 0) return reader.Accept(priority);
            if (strcmp(key, "message") == 0) return reader.Accept(message);
            if (strcmp(key, "endTime") == 0) return reader.Accept(endTime);
            if (strcmp(key, "UniqueMsgID") == 0) return reader.Accept(UniqueMsgID);
            if (strcmp(key, "startTime") == 0) return reader.Accept(startTime);
            return reader.Ignore();
        }

        void DetailedMessageData::Reflect(AZ::ReflectContext* reflection)
        {

            AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

            if (serializeContext)
            {
                serializeContext->Class<DetailedMessageData>()->Version(1);
            }

            AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
            if (behaviorContext)
            {
                behaviorContext->Class<DetailedMessageData>("CloudGemMessageOfTheDay_DetailedMessageData")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)
                ->Property("priority", BehaviorValueProperty(&DetailedMessageData::priority))
                ->Property("message", BehaviorValueProperty(&DetailedMessageData::message))
                ->Property("endTime", BehaviorValueProperty(&DetailedMessageData::endTime))
                ->Property("UniqueMsgID", BehaviorValueProperty(&DetailedMessageData::UniqueMsgID))
                ->Property("startTime", BehaviorValueProperty(&DetailedMessageData::startTime))
                ;
            }

        }

        bool DetailedMessageList::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
        {
            if (strcmp(key, "list") == 0) return reader.Accept(list);
            return reader.Ignore();
        }

        void DetailedMessageList::Reflect(AZ::ReflectContext* reflection)
        {

            AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

            if (serializeContext)
            {
                serializeContext->Class<DetailedMessageList>()->Version(1);
            }

            AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
            if (behaviorContext)
            {
                behaviorContext->Class<DetailedMessageList>("CloudGemMessageOfTheDay_DetailedMessageList")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)
                ->Property("list", BehaviorValueProperty(&DetailedMessageList::list))
                ;
            }

        }
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
