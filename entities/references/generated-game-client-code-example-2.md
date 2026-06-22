# Generated Game Client Code Example (part 2)

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

void Deactivate() override
        {
            CloudGemMessageOfTheDayRequestBus::Handler::BusDisconnect();
        }

static void Reflect(AZ::ReflectContext* reflection)
        {
            MessageData::Reflect(reflection);
            PutAdminMessagesReturnType::Reflect(reflection);
            DetailedMessageData::Reflect(reflection);
            DetailedMessageList::Reflect(reflection);
            MessageList::Reflect(reflection);

AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);
            if (serializeContext)
            {
                // we must include any fields we want to expose to the editor or lua in the serialize context
                serializeContext->Class<CloudGemMessageOfTheDayClientComponent>()
                    ->Version(1);

AZ::EditContext* editContext = serializeContext->GetEditContext();
                if (editContext)
                {
                    editContext->Class<CloudGemMessageOfTheDayClientComponent>("CloudGemMessageOfTheDayClientComponent", "CloudGemMessageOfTheDay Component")
                        ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                            ->Attribute(AZ::Edit::Attributes::Category, "Cloud Canvas Gems")
                            ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, `AZ_CRC`("Game"));
                }
            }

AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
            if (behaviorContext)
            {
                behaviorContext->EBus<CloudGemMessageOfTheDayRequestBus>("CloudGemMessageOfTheDayRequestBus")
                    // one of these for each function
                    ->Event("PutAdminMessages", &CloudGemMessageOfTheDayRequestBus::Events::PutAdminMessages)
                    ->Event("GetAdminMessages", &CloudGemMessageOfTheDayRequestBus::Events::GetAdminMessages)
                    ;
                behaviorContext->EBus<CloudGemMessageOfTheDayNotificationBus>("CloudGemMessageOfTheDayNotificationBus")
                    ->Handler<BehaviorCloudGemMessageOfTheDayNotificationBusHandler>()
                ;
            }
        }

// Functions from the swagger definitions

void PutAdminMessages(const AZStd::string& msg_id, const MessageData& msg, CloudGemMessageOfTheDayResponseHandler* responseHandler) override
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

void GetAdminMessages(const int& index, const int& count, const AZStd::string& filter, CloudGemMessageOfTheDayResponseHandler* responseHandler) override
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

};

bool MessageData::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
    {

if (strcmp(key, "priority") == 0) return reader.Accept(priority);

if (strcmp(key, "message") == 0) return reader.Accept(message);

if (strcmp(key, "endTime") == 0) return reader.Accept(endTime);

if (strcmp(key, "startTime") == 0) return reader.Accept(startTime);

return reader.Ignore();
    }

void MessageData::Reflect(AZ::ReflectContext* reflection)
    {
        AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

if (serializeContext)
        {
            serializeContext->Class<MessageData>()
                ->Version(1);
        }

AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
        if (behaviorContext)
        {
            behaviorContext->Class<MessageData>("CloudGemMessageOfTheDay_MessageData")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)

->Property("priority", BehaviorValueProperty(&MessageData::priority))

->Property("message", BehaviorValueProperty(&MessageData::message))

->Property("endTime", BehaviorValueProperty(&MessageData::endTime))

->Property("startTime", BehaviorValueProperty(&MessageData::startTime))

;
        }
    }

bool PutAdminMessagesReturnType::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
    {
        return reader.Ignore();
    }

void PutAdminMessagesReturnType::Reflect(AZ::ReflectContext* reflection)
    {
        AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

if (serializeContext)
        {
            serializeContext->Class<PutAdminMessagesReturnType>()
                ->Version(1);
        }

AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
        if (behaviorContext)
        {
            behaviorContext->Class<PutAdminMessagesReturnType>("CloudGemMessageOfTheDay_PutAdminMessagesReturnType")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)

;
        }
    }

bool DetailedMessageData::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
    {
        if (strcmp(key, "priority") == 0) return reader.Accept(priority);
        if (strcmp(key, "message") == 0) return reader.Accept(message);
        if (strcmp(key, "endTime") == 0) return reader.Accept(endTime);
        if (strcmp(key, "UniqueMsgID") == 0) return reader.Accept(UniqueMsgID);
        if (strcmp(key, "startTime") == 0) return reader.Accept(startTime);
        return reader.Ignore();
    }

void DetailedMessageData::Reflect(AZ::ReflectContext* reflection)
    {

AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

if (serializeContext)
        {
            serializeContext->Class<DetailedMessageData>()->Version(1);
        }

AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
        if (behaviorContext)
        {
            behaviorContext->Class<DetailedMessageData>("CloudGemMessageOfTheDay_DetailedMessageData")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)
                ->Property("priority", BehaviorValueProperty(&DetailedMessageData::priority))
                ->Property("message", BehaviorValueProperty(&DetailedMessageData::message))
                ->Property("endTime", BehaviorValueProperty(&DetailedMessageData::endTime))
                ->Property("UniqueMsgID", BehaviorValueProperty(&DetailedMessageData::UniqueMsgID))
                ->Property("startTime", BehaviorValueProperty(&DetailedMessageData::startTime))
            ;
        }

}

bool DetailedMessageList::OnJsonKey(const char* key, CloudGemFramework::JsonReader& reader)
    {
        if (strcmp(key, "list") == 0) return reader.Accept(list);
        return reader.Ignore();
    }

void DetailedMessageList::Reflect(AZ::ReflectContext* reflection)
    {

AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);

if (serializeContext)
        {
            serializeContext->Class<DetailedMessageList>()->Version(1);
        }

AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflection);
        if (behaviorContext)
        {
            behaviorContext->Class<DetailedMessageList>("CloudGemMessageOfTheDay_DetailedMessageList")
                ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)
                ->Property("list", BehaviorValueProperty(&DetailedMessageList::list))
            ;
        }

}

} // ServiceAPI
} // CloudGemMessageOfTheDay
```

## Examining the Generated Game Client Code

Further detail on the generated game client code example from the previous section is laid out in the table below. The location in the code that each comment refers to is given by the line numbers.

****

| **Line Number** | **Description** |
| --- | --- |
| 24, 25 | The API's C++ namespace. It is invariably <resource-group-name>::ServiceApi. |
| 56, 75, 110, 124 | As the swagger file defines it, the PutAdminMessageReturnType struct holds the PUT operation's return data. Here that turns out to be an empty object carrying no properties. |
| 67, 92, 112, 137 | Serializing PutAdminMessageReturnType objects into JSON text is handled by the generated WriteJson method. Sending the data to the service requires JSON form. Each type definition in the swagger.json file gets a comparable function. |
| 150 | A class carrying information shared across all of the service's requests is defined by the CLOUD_GEM_SERVICE macro. |
| 152 | Initialization of the generated component triggers the `Configure` function. Drop code into this function to alter the service's default configuration. The snippet below, for instance, lengthens the timeout on `GetServiceStatus` requests. <pre>void Configure()<br />{<br />    GetServiceStatusRequestJob::GetDefaultConfig()->requestTimeoutMs = 20000;<br />}</pre> Regenerating the client wipes out whatever changes you made to the `Configure` method. |
| 157, 202 | Each operation declared in the swagger.json file gets a Request class such as PutAdminMessagesRequest. The HTTP method and path used to issue the request are wrapped up in that class. The class's Parameters struct lays out the fields for each request parameter the swagger file names. |
| 200, 240 | API requests are run asynchronously by the Lumberyard job system. The CloudGemFramework::ServiceRequestJob class does this work, specialized by the PutAdminMessagesRequest class declared earlier. An alias for that type is created by the C++ using statement. |
| 243 | Defines the CloudGemMessageOfTheDayNotifications EBus that fires once a request has finished. A success and an error notification method are each defined for every operation named in the swagger.json file. |
| 291 | Defines a handler (BehaviorCloudGemMessageOfTheDayNotificationBusHandler) on the notification EBus that relays notifications onward to Lua code. |
| 340 | Defines an EBus (CloudGemMessageOfTheDayRequestBus) that kicks off requests. |
| 344 | Defines a class (CloudGemMessageOfTheDayResponseHandler) that deals with responses. Out of the box, responses are routed to the notification EBus defined earlier. |
| 374 | Defines a client component (CloudGemMessageOfTheDayClientComponent) that draws on the request job classes PutAdminMessagesRequest (line 157) and GetAdminMessagesRequest (line 202) to build the request EBus handler BehaviorCloudGemMessageOfTheDayNotificationBusHandler (line 291). |
