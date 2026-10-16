# CloudGemMessageOfTheDay::ServiceAPI generated client: Generated Game Client Code Example, Whole GET admin-messages request and job alias



Save as `GetRequest.h`. Use the [generated-client module set](INDEX.md); its [`PutRequest.h`](whole-put-admin-message-request-and-job-alias.md) dependency must be available. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#pragma once
#include "PutRequest.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        class GetAdminMessagesRequest
        : public CloudGemFramework::ServiceRequest
        {

            public:

            SERVICE_REQUEST(CloudGemMessageOfTheDay, HttpMethod::HTTP_GET, "/admin/messages");

            struct Parameters
            {

                int index;
                int count;
                AZStd::string filter;

                bool BuildRequest(CloudGemFramework::RequestBuilder& request)
                {
                    bool ok = true;
                    ok = ok && request.AddQueryParameter("index", index);
                    ok = ok && request.AddQueryParameter("count", count);
                    ok = ok && request.AddQueryParameter("filter", filter);
                    ok = ok && request.WriteJsonBodyParameter(*this);
                    return ok;
                }

                inline bool WriteJson(CloudGemFramework::JsonWriter& writer) const
                {
                    bool ok = true;
                    return ok;
                }

            };

            DetailedMessageList result;
            Parameters parameters;

        };

        using GetAdminMessagesRequestJob = CloudGemFramework::ServiceRequestJob<GetAdminMessagesRequest>;
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
