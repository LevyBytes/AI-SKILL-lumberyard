# Generated Game Client Code Example (part 1)

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

### Generated Game Client Code Example

The `swagger.json` file for the Message of the Day Gem that ships with Lumberyard produced the client code below. Many operations are declared in the gem's swagger file. To keep things short, the example covers client code for just these `GET` and `PUT` operations:
+ `GET /admin/messages?index={index}&count={count}&filter={filter}`
+ `PUT /admin/messages/{msg_id}`

For commentary, see the [Examining the Generated Game Client Code](#cloud-canvas-cgf-service-api-game-clients-generated-game-client-code-comments) section that comes after the example.

```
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

namespace CloudGemMessageOfTheDay {
namespace ServiceAPI {

const char* LmbrAWS_CodeGen_PutAdminMessagesReturnType_UUID= "{ec889bb0-c329-11e6-b753-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_Component_UUID= "{ec8874a1-c329-11e6-accd-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_ResponseHandler_UUID= "{ec8874a4-c329-11e6-a067-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_NotificationBus1_UUID= "{ec8874a2-c329-11e6-a661-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_RequestBus1_UUID= "{ec8874a3-c329-11e6-a1e9-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_DeleteAdminMessagesReturnType_UUID= "{ec889bb1-c329-11e6-aa94-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_DetailedMessageList_UUID= "{ec889bb4-c329-11e6-8650-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_ServiceStatus_UUID= "{45baaccf-c88b-11e6-b813-80a589a02a3d}";
    const char* LmbrAWS_CodeGen_DetailedMessageData_UUID= "{ec889bb3-c329-11e6-bf48-80a589a02a3d}";

// redefs

bool WriteJson(CloudGemFramework::JsonWriter& writer, const int& item)
    {
        return writer.Int(item);
    }

bool WriteJson(CloudGemFramework::JsonWriter& writer, const AZStd::string& item)
    {
        return writer.String(item);
    }

bool WriteJson(CloudGemFramework::JsonWriter& writer, const float& item)
    {
        return writer.Double(static_cast<double>(item));
    }

struct PutAdminMessagesReturnType
    {

AZ_TYPE_INFO(PutAdminMessagesReturnType, LmbrAWS_CodeGen_PutAdminMessagesReturnType_UUID)
        AZ_CLASS_ALLOCATOR(PutAdminMessagesReturnType, AZ::SystemAllocator, 0)

bool OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader);
        static void Reflect(AZ::ReflectContext* reflection);

};

bool WriteJson(CloudGemFramework::JsonWriter& writer, const PutAdminMessagesReturnType& item)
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

bool WriteJson(CloudGemFramework::JsonWriter& writer, const DetailedMessageData& item)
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

using DetailedMessageListPropertyList = AZStd::vector<DetailedMessageData>;

bool WriteJson(CloudGemFramework::JsonWriter& writer, const DetailedMessageListPropertyList& list)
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

bool WriteJson(CloudGemFramework::JsonWriter& writer, const DetailedMessageList& item)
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

void Configure()
    {
        // Insert any necessary CloudGemFramework configuration here
    }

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

bool WriteJson(CloudGemFramework::JsonWriter& writer) const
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

bool WriteJson(CloudGemFramework::JsonWriter& writer) const
            {
                bool ok = true;
                return ok;
            }

};

DetailedMessageList result;
        Parameters parameters;

};

using GetAdminMessagesRequestJob = CloudGemFramework::ServiceRequestJob<GetAdminMessagesRequest>;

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

void OnPostAdminMessagesRequestSuccess(const DetailedMessageData response) override
        {
            Call(FN_OnPostAdminMessagesRequestSuccess, response);
        }

void OnPostAdminMessagesRequestError(const CloudGemFramework::Error error) override
        {
            Call(FN_OnPostAdminMessagesRequestError, error);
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

class CloudGemMessageOfTheDayClientComponent
        : public AZ::Component
        , public CloudGemMessageOfTheDayRequestBus::Handler
    {
    public:
        AZ_COMPONENT(CloudGemMessageOfTheDayClientComponent, LmbrAWS_CodeGen_Component_UUID);
        virtual ~CloudGemMessageOfTheDayClientComponent() = default;

AZStd::scoped_ptr<CloudGemMessageOfTheDayResponseHandler> m_defaultResponseHandler;

void Init() override
        {
            m_defaultResponseHandler.reset(new CloudGemMessageOfTheDayResponseHandler());
            CloudGemMessageOfTheDay::ServiceAPI::Configure();
        }

void Activate() override
        {
            CloudGemMessageOfTheDayRequestBus::Handler::BusConnect(m_entity->GetId());
        }
