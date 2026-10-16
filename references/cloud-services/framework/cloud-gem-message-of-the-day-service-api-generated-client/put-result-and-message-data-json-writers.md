# CloudGemMessageOfTheDay::ServiceAPI generated client



Save as `ResultTypes.h`. Use the [generated-client module set](INDEX.md); its [`MessageData.h`](message-data-definition.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "MessageData.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        struct PutAdminMessagesReturnType
        {

            AZ_TYPE_INFO(PutAdminMessagesReturnType, LmbrAWS_CodeGen_PutAdminMessagesReturnType_UUID)
            AZ_CLASS_ALLOCATOR(PutAdminMessagesReturnType, AZ::SystemAllocator, 0)

            bool OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader);
            static void Reflect(AZ::ReflectContext* reflection);

        };

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const PutAdminMessagesReturnType& item)
        {
            bool ok = true;
            ok = ok && writer.StartObject();
            ok = ok && writer.EndObject();
            return ok;
        }

        struct DetailedMessageData
        {

            AZ_TYPE_INFO(DetailedMessageData, LmbrAWS_CodeGen_DetailedMessageData_UUID)
            AZ_CLASS_ALLOCATOR(DetailedMessageData, AZ::SystemAllocator, 0)

            int priority;
            AZStd::string message;
            AZStd::string endTime;
            AZStd::string UniqueMsgID;
            AZStd::string startTime;

            bool OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader);
            static void Reflect(AZ::ReflectContext* reflection);

        };

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const DetailedMessageData& item)
        {
            bool ok = true;
            ok = ok && writer.StartObject();
            ok = ok && writer.Key("priority");
            ok = ok && WriteJson(writer, item.priority);
            ok = ok && writer.Key("message");
            ok = ok && WriteJson(writer, item.message);
            ok = ok && writer.Key("endTime");
            ok = ok && WriteJson(writer, item.endTime);
            ok = ok && writer.Key("UniqueMsgID");
            ok = ok && WriteJson(writer, item.UniqueMsgID);
            ok = ok && writer.Key("startTime");
            ok = ok && WriteJson(writer, item.startTime);
            ok = ok && writer.EndObject();
            return ok;
        }
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
