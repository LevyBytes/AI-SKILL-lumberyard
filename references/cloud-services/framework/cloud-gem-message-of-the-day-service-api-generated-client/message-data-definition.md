# Message data declaration and writer

Save as `MessageData.h` beside [Common.h](headers-namespaces-uuids-and-primitive-json-writers.md). The four fields follow the bundled Swagger MessageData schema. This example-only type UUID must not replace an existing project type UUID.

```cpp
#pragma once
#include "Common.h"

namespace CloudGemMessageOfTheDay {
namespace ServiceAPI {
struct MessageData
{
    AZ_TYPE_INFO(MessageData, "{BF10D2D4-1F3D-44D9-927D-A62423B34E29}")
    AZ_CLASS_ALLOCATOR(MessageData, AZ::SystemAllocator, 0)
    int priority = 0;
    AZStd::string message;
    AZStd::string endTime;
    AZStd::string startTime;
    bool OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader);
    static void Reflect(AZ::ReflectContext* reflection);
};

inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const MessageData& item)
{
    return writer.StartObject()
        && writer.Key("priority") && WriteJson(writer, item.priority)
        && writer.Key("message") && WriteJson(writer, item.message)
        && writer.Key("endTime") && WriteJson(writer, item.endTime)
        && writer.Key("startTime") && WriteJson(writer, item.startTime)
        && writer.EndObject();
}
} // ServiceAPI
} // CloudGemMessageOfTheDay
```
