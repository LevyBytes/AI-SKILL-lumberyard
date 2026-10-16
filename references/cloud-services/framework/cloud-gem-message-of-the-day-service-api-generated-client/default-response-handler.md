# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Default response handler



Save as `Response.h`. Use the [generated-client module set](INDEX.md); its [`Behavior.h`](behavior-notification-handler-and-request-bus.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "Behavior.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        // This class is used as a parameter for all requests and throws the response on the CloudGemMessageOfTheDayNotificationBus
        // Inherit from this to define custom behavior.
        class CloudGemMessageOfTheDayResponseHandler
        {
            public:
            AZ_TYPE_INFO(CloudGemMessageOfTheDayResponseHandler, LmbrAWS_CodeGen_ResponseHandler_UUID)
            AZ_CLASS_ALLOCATOR(CloudGemMessageOfTheDayResponseHandler, AZ::SystemAllocator, 0)

            virtual ~CloudGemMessageOfTheDayResponseHandler() {}

            virtual void HandlePutAdminMessagesSuccess(PutAdminMessagesRequestJob* job, AZ::Entity* entity)
            {
                EBUS_EVENT_ID(entity->GetId(), CloudGemMessageOfTheDayNotificationBus, OnPutAdminMessagesRequestSuccess, job->result);
            }

            virtual void HandlePutAdminMessagesError(PutAdminMessagesRequestJob* job, AZ::Entity* entity)
            {
                EBUS_EVENT_ID(entity->GetId(), CloudGemMessageOfTheDayNotificationBus, OnPutAdminMessagesRequestError, job->error);
            }

            virtual void HandleGetAdminMessagesSuccess(GetAdminMessagesRequestJob* job, AZ::Entity* entity)
            {
                EBUS_EVENT_ID(entity->GetId(), CloudGemMessageOfTheDayNotificationBus, OnGetAdminMessagesRequestSuccess, job->result);
            }

            virtual void HandleGetAdminMessagesError(GetAdminMessagesRequestJob* job, AZ::Entity* entity)
            {
                EBUS_EVENT_ID(entity->GetId(), CloudGemMessageOfTheDayNotificationBus, OnGetAdminMessagesRequestError, job->error);
            }

        };
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
