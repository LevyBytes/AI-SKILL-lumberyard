# CloudGemMessageOfTheDayClientComponent: Client PUT and GET asynchronous request methods



Save as `Requests.cpp`. Use the [generated-client module set](../cloud-gem-message-of-the-day-service-api-generated-client/INDEX.md); its [`Client.h`](client-component-lifecycle.md) dependency must be available. Keep the entity, component and any custom response handler alive until outstanding jobs finish. Compile each `.cpp` once against the matching historical Cloud Gem Framework SDK.

```cpp
#include "Client.h"

namespace CloudGemMessageOfTheDay {
    namespace ServiceAPI {
        // Functions from the swagger definitions

        void CloudGemMessageOfTheDayClientComponent::PutAdminMessages(const AZStd::string& msg_id, const MessageData& msg, CloudGemMessageOfTheDayResponseHandler* responseHandler)
        {

            if (responseHandler == nullptr)
            {
                responseHandler = AZStd::get_pointer(m_defaultResponseHandler);
            }

            // create job
            PutAdminMessagesRequestJob* job = PutAdminMessagesRequestJob::Create(
            [responseHandler, this](PutAdminMessagesRequestJob* job)
            {
                // handle success
                responseHandler->HandlePutAdminMessagesSuccess(job, m_entity);
            },
            [responseHandler, this](PutAdminMessagesRequestJob* job)
            {
                // handle error
                responseHandler->HandlePutAdminMessagesError(job, m_entity);
            }
            );

            job->parameters.msg = msg;
            job->parameters.msg_id = msg_id;

            job->Start();

        }

        void CloudGemMessageOfTheDayClientComponent::GetAdminMessages(const int& index, const int& count, const AZStd::string& filter, CloudGemMessageOfTheDayResponseHandler* responseHandler)
        {

            if (responseHandler == nullptr)
            {
                responseHandler = AZStd::get_pointer(m_defaultResponseHandler);
            }

            // create job
            GetAdminMessagesRequestJob* job = GetAdminMessagesRequestJob::Create(
            [responseHandler, this](GetAdminMessagesRequestJob* job)
            {
                // handle success
                responseHandler->HandleGetAdminMessagesSuccess(job, m_entity);
            },
            [responseHandler, this](GetAdminMessagesRequestJob* job)
            {
                // handle error
                responseHandler->HandleGetAdminMessagesError(job, m_entity);
            }
            );

            job->parameters.index = index;
            job->parameters.count = count;
            job->parameters.filter = filter;

            job->Start();

        }
    } // ServiceAPI
} // CloudGemMessageOfTheDay
```
