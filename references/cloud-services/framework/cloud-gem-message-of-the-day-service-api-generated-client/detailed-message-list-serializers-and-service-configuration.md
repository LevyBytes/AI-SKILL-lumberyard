# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, DetailedMessageList serializers and service configuration



Save as `MessageList.h`. Use the [generated-client module set](INDEX.md); its [`ResultTypes.h`](put-result-and-message-data-json-writers.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "ResultTypes.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        using DetailedMessageListPropertyList = AZStd::vector<DetailedMessageData>;

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const DetailedMessageListPropertyList& list)
        {
            bool ok = true;
            ok = ok && writer.StartArray();
            for (auto item : list)
            {
                ok = ok && WriteJson(writer, item);
            }
            ok = ok && writer.EndArray();
            return ok;
        }

        struct DetailedMessageList
        {

            AZ_TYPE_INFO(DetailedMessageList, LmbrAWS_CodeGen_DetailedMessageList_UUID)
            AZ_CLASS_ALLOCATOR(DetailedMessageList, AZ::SystemAllocator, 0)

            DetailedMessageListPropertyList list;

            bool OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader);
            static void Reflect(AZ::ReflectContext* reflection);

        };

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const DetailedMessageList& item)
        {
            bool ok = true;
            ok = ok && writer.StartObject();

            ok = ok && writer.Key("list");
            ok = ok && WriteJson(writer, item.list);

            ok = ok && writer.EndObject();
            return ok;
        }

        // Service RequestJobs
        CLOUD_GEM_SERVICE(CloudGemMessageOfTheDay);

        inline void Configure()
        {
            // Insert any necessary CloudGemFramework configuration here
        }
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
