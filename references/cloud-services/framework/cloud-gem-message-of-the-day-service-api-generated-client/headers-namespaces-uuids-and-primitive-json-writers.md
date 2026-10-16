# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Headers, namespaces, UUIDs and primitive JSON writers



Save as `Common.h`. Use the [generated-client module set](INDEX.md); its [`Common.h`](headers-namespaces-uuids-and-primitive-json-writers.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
// Example Generated Game Client
#pragma once
#include <AzCore/Component/Component.h>
#include <AzCore/Component/Entity.h>
#include <AzCore/Component/ComponentBus.h>
#include <AzCore/EBus/EBus.h>
#include <AzCore/Memory/SystemAllocator.h>
#include <AzCore/Rtti/BehaviorContext.h>
#include <AzCore/Serialization/EditContext.h>
#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/std/smart_ptr/scoped_ptr.h>
#include <AzCore/std/string/conversions.h>

#if defined (PLATFORM_SUPPORTS_AWS_NATIVE_SDK)
#include <aws/core/http/HttpRequest.h>
#include <aws/core/http/HttpResponse.h>
#endif // (PLATFORM_SUPPORTS_AWS_NATIVE_SDK)

#include <LmbrAWS/ILmbrAWS.h>

#include <CloudGemFramework/ServiceRequestJob.h>

#include "StdAfx.h"


#include <AzCore/std/containers/vector.h>
#include <cstring>

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        constexpr const char* LmbrAWS_CodeGen_PutAdminMessagesReturnType_UUID= "{ec889bb0-c329-11e6-b753-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_Component_UUID= "{ec8874a1-c329-11e6-accd-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_ResponseHandler_UUID= "{ec8874a4-c329-11e6-a067-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_NotificationBus1_UUID= "{ec8874a2-c329-11e6-a661-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_RequestBus1_UUID= "{ec8874a3-c329-11e6-a1e9-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_DeleteAdminMessagesReturnType_UUID= "{ec889bb1-c329-11e6-aa94-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_DetailedMessageList_UUID= "{ec889bb4-c329-11e6-8650-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_ServiceStatus_UUID= "{45baaccf-c88b-11e6-b813-80a589a02a3d}";
        constexpr const char* LmbrAWS_CodeGen_DetailedMessageData_UUID= "{ec889bb3-c329-11e6-bf48-80a589a02a3d}";

        // redefs

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const int& item)
        {
            return writer.Int(item);
        }

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const AZStd::string& item)
        {
            return writer.String(item);
        }

        inline bool WriteJson(CloudGemFramework::JsonWriter& writer, const float& item)
        {
            return writer.Double(static_cast<double>(item));
        }



    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
