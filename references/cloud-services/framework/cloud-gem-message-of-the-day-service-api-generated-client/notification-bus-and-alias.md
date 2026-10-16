# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Notification bus and alias



Save as `Notifications.h`. Use the [generated-client module set](INDEX.md); its [`GetRequest.h`](whole-get-admin-messages-request-and-job-alias.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "GetRequest.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        // Notification bus for this component
        class CloudGemMessageOfTheDayNotifications
        : public AZ::ComponentBus
        {
            public:

            /**
            * Sent when the request is a success
            *
            * Params:
            *    jsonOutput:       The output receieved from the Lambda call
            *    request:          The AWS Lambda request object
            */
            virtual void OnPutAdminMessagesRequestSuccess(const PutAdminMessagesReturnType response) { }

            /**
            * Sent when the request fails
            *
            * Params:
            *    error:           The output receieved from the Lambda call;
            *                     could be function error or an issue with the request
            *    request:         The AWS Lambda request object
            */
            virtual void OnPutAdminMessagesRequestError(const CloudGemFramework::Error error) { }

            /**
            * Sent when the request is a success
            *
            * Params:
            *    jsonOutput:       The output receieved from the Lambda call
            *    request:          The AWS Lambda request object
            */

            virtual void OnGetAdminMessagesRequestSuccess(const DetailedMessageList response) { }

            /**
            * Sent when the request fails
            *
            * Params:
            *    error:           The output receieved from the Lambda call;
            *                     could be function error or an issue with the request
            *    request:         The AWS Lambda request object
            */
            virtual void OnGetAdminMessagesRequestError(const CloudGemFramework::Error error) { }

        };

        using CloudGemMessageOfTheDayNotificationBus = AZ::EBus<CloudGemMessageOfTheDayNotifications>;
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
