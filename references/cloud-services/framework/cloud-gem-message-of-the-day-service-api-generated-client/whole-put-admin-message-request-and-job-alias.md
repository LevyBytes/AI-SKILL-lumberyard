# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Whole PUT admin-message request and job alias



Save as `PutRequest.h`. Use the [generated-client module set](INDEX.md); its [`MessageList.h`](detailed-message-list-serializers-and-service-configuration.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "MessageList.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        class PutAdminMessagesRequest
        : public CloudGemFramework::ServiceRequest
        {
            public:
            SERVICE_REQUEST(CloudGemMessageOfTheDay, HttpMethod::HTTP_PUT, "/admin/messages/{msg_id}");

            struct Parameters
            {

                AZStd::string msg_id;

                MessageData msg;

                bool BuildRequest(CloudGemFramework::RequestBuilder& request)
                {
                    bool ok = true;

                    ok = ok && request.SetPathParameter("{""msg_id""}", msg_id);

                    ok = ok && request.WriteJsonBodyParameter(*this);
                    return ok;
                }

                inline bool WriteJson(CloudGemFramework::JsonWriter& writer) const
                {
                    bool ok = true;

                    ok = ok && CloudGemMessageOfTheDay::ServiceAPI::WriteJson(writer, msg);

                    return ok;
                }
            };

            PutAdminMessagesReturnType result;

            Parameters parameters;
        };

        using PutAdminMessagesRequestJob = CloudGemFramework::ServiceRequestJob<PutAdminMessagesRequest>;
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
