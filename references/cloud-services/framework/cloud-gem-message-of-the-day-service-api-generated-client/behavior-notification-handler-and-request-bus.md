# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Behavior notification handler and request bus



Save as `Behavior.h`. Use the [generated-client module set](INDEX.md); its [`Notifications.h`](notification-bus-and-alias.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "Notifications.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        class BehaviorCloudGemMessageOfTheDayNotificationBusHandler
        : public CloudGemMessageOfTheDayNotificationBus::Handler, public AZ::BehaviorEBusHandler
        {
            public:
            AZ_EBUS_BEHAVIOR_BINDER(BehaviorCloudGemMessageOfTheDayNotificationBusHandler, LmbrAWS_CodeGen_NotificationBus1_UUID, AZ::SystemAllocator
            , OnPutAdminMessagesRequestSuccess
            , OnPutAdminMessagesRequestError
            , OnGetAdminMessagesRequestSuccess
            , OnGetAdminMessagesRequestError
            );

            void OnPutAdminMessagesRequestSuccess(const PutAdminMessagesReturnType response) override
            {
                Call(FN_OnPutAdminMessagesRequestSuccess, response);
            }

            void OnPutAdminMessagesRequestError(const CloudGemFramework::Error error) override
            {
                Call(FN_OnPutAdminMessagesRequestError, error);
            }

            void OnGetAdminMessagesRequestSuccess(const DetailedMessageList response) override
            {
                Call(FN_OnGetAdminMessagesRequestSuccess, response);
            }

            void OnGetAdminMessagesRequestError(const CloudGemFramework::Error error) override
            {
                Call(FN_OnGetAdminMessagesRequestError, error);
            }

        };

        class CloudGemMessageOfTheDayResponseHandler;

        // Request bus for this component
        class CloudGemMessageOfTheDayRequests
        : public AZ::ComponentBus
        {

            public:

            virtual ~CloudGemMessageOfTheDayRequests() {}

            virtual void PutAdminMessages(const AZStd::string& msg_id, const MessageData& msg, CloudGemMessageOfTheDayResponseHandler* responseHandler) { }
            virtual void GetAdminMessages(const int& index, const int& count, const AZStd::string& filter, CloudGemMessageOfTheDayResponseHandler* responseHandler) { }

        };

        using CloudGemMessageOfTheDayRequestBus = AZ::EBus<CloudGemMessageOfTheDayRequests>;
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
