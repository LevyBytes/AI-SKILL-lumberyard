# Calling A Game Api, Game Clients

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Calling a Game API; Game Clients.

## Calling a Game API

### Calling a Game API

Invoking your API operations is possible through C++, the client component, a request job, or Lua.

**Topics**
+ [Calling an API from C++](#cloud-canvas-cgf-service-api-game-clients-calling-apis-c)
+ [Using Lua to Call an API](#cloud-canvas-cgf-service-api-game-clients-calling-apis-lua)

### Calling an API from C++

One way to fire a service API from C++ is through an EBus event handler on the generated client component. The generated service request job class can also be used straight away. When the calls originate from a component, the client component tends to be the better fit. When you need to run a chain of operations, lean toward the job class.

### Using the Client Component to Call an API

Drawn from the `CloudGemLeaderboard` service API, the example below shows a component that fires `GetServiceStatusRequestJob`. The request's response can reach you in two ways:

1. Through an object derived from the service's response handler.

1. By hooking into the generated component's notification bus.

Both approaches appear in the example.

```
// Sample API Caller
#include <AzCore/Component/Component.h>
#include <AzCore/Component/Entity.h>
#include <AzCore/Serialization/EditContext.h>
#include <AzCore/Serialization/SerializeContext.h>
#include <AzCore/EBus/EBus.h>

#include <AWS/ServiceAPI/CloudGemLeaderboardClientComponent.h>
#include <CloudGemLeaderboard/CloudGemLeaderboardBus.h>
class SampleResponseHandler
    : public CloudGemLeaderboard::ServiceAPI::CloudGemLeaderboardResponseHandler
{
public:
    void HandleGetServiceStatusSuccess(CloudGemLeaderboard::ServiceAPI::GetServiceStatusRequestJob* job, AZ::Entity* entity) override
    {
        //Look at job->result for response data
        AZ_Printf("Got response: %s", job->result.status.c_str());
    }

void HandleGetServiceStatusError(CloudGemLeaderboard::ServiceAPI::GetServiceStatusRequestJob* job, AZ::Entity* entity) override
    {
        //Look at job->error for error data
    }
};

class SampleAPICallerComponent
    : public AZ::Component
    , public CloudGemLeaderboard::ServiceAPI::CloudGemLeaderboardNotificationBus::Handler
{
public:
    SampleResponseHandler* m_responseHandler;
    AZ_COMPONENT(SampleAPICallerComponent, "{aedd6408-e2f0-4250-a181-b0ef41085a94}");
    virtual ~SampleAPICallerComponent() = default;
    static void Reflect(AZ::ReflectContext* reflection)
    {
        AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);
        if (serializeContext)
        {
            // We must include any fields we want to expose to the editor or Lua in the serialize context
            serializeContext->Class<SampleAPICallerComponent>()
                ->Version(1);

AZ::EditContext* editContext = serializeContext->GetEditContext();
            if (editContext)
            {
                editContext->Class<SampleAPICallerComponent>("SampleAPICallerComponent", "Component to call CloudGemLeaderboard GetServiceStatus")
                    ->ClassElement(AZ::Edit::ClassElements::EditorData, "")
                        ->Attribute(AZ::Edit::Attributes::AppearsInAddComponentMenu, AZ_CRC("Game"));
            }
        }
    }
    void Activate() override
    {
        CloudGemLeaderboard::ServiceAPI::CloudGemLeaderboardNotificationBus::Handler::BusConnect(m_entity->GetId());
        CallGetServiceStatus();
    }

void CallGetServiceStatus()
    {
        // To get the response on the CloudGemLeaderboardNotificationBus
        EBUS_EVENT_ID(m_entity->GetId(), CloudGemLeaderboard::ServiceAPI::CloudGemLeaderboardRequestBus, GetServiceStatus, nullptr);
        // To get the response in a special response handler
        m_responseHandler = new SampleResponseHandler();
        EBUS_EVENT_ID(m_entity->GetId(), CloudGemLeaderboard::ServiceAPI::CloudGemLeaderboardRequestBus, GetServiceStatus, m_responseHandler);
    }

void OnGetServiceStatusRequestSuccess(const CloudGemLeaderboard::ServiceAPI::ServiceStatus response) override
    {
        // handle success
        AZ_Printf("Got response: %s", response.status.c_str());
    }

void OnGetServiceStatusRequestError(const CloudGemFramework::Error error) override
    {
        // handle failure
    }

void Deactivate() override
    {
        CloudGemLeaderboard::ServiceAPI::CloudGemLeaderboardNotificationBus::Handler::BusDisconnect();
        delete m_responseHandler;
    }
};
```

### Using the Request Job to Call an API

There are cases where you want tighter control over the way your background jobs run. You might, for example, want to switch the thread pool certain requests draw on, or run several requests on a background thread. Making such adjustments is possible by driving the generated request job classes yourself.

At its most basic, the request job class can be used as the example below shows. This matches the code on line 452 of the generated request component.

```
PutAdminMessagesRequestJob* job = PutAdminMessagesRequestJob::Create(
    [responseHandler, this](PutAdminMessagesRequestJob* job)
    {
        // Handle success
        responseHandler->HandlePutAdminMessagesSuccess(job, m_entity);
    },
    [responseHandler, this](PutAdminMessagesRequestJob* job)
    {
        // Handle error
        responseHandler->HandlePutAdminMessagesError(job, m_entity);
    }
);

job->parameters.msg = msg;
job->parameters.msg_id = msg_id;

job->Start();
```

For more ways to put the request job class to use, dig into the `ServiceApiRequestJob` class definition and consult [Running AWS API Jobs Using the Cloud Gem Framework ](cloud-canvas-cgf-aws-api-jobs.md).

### Using Lua to Call an API

Firing a service API from a Lua script is demonstrated by the code example below.

```
-- Service status getter
local leaderboardstatusgetter = {
    Properties = {
    }
}

function leaderboardstatusgetter:OnActivate()
    self.notificationHandler = CloudGemLeaderboardNotificationBus.Connect(self, self.entityId)
    CloudGemLeaderboardRequestBus.Event.GetServiceStatus(self.entityId, nil)
end

function leaderboardstatusgetter:OnDeactivate()
    self.notificationHandler:Disconnect()
end

function leaderboardstatusgetter:OnGetServiceStatusRequestSuccess(response)
    Debug.Log(response.status)
end

function leaderboardstatusgetter:OnGetServiceStatusRequestError(error)
    Debug.Log(error.message)
end

return leaderboardstatusgetter
```

## Game Clients

### Game Clients

Game clients for your service API can be generated by the Cloud Gem Framework.

Some of the API operations are ones the game client may fire for the player, whereas the rest stay reachable only by other tools. By default, an Amazon Cognito identity pool is how the client takes on the `Player` role to obtain its AWS credentials. The diagram below depicts that flow, which [Player Identity](cloud-canvas-rm-security-player-identity.md) covers in full.

### Generating a Game Client

Producing a game client is straightforward.

**To generate a game client**
Run the command below:

```
lmbr_aws cloud-gem-framework generate-service-api-code --resource-group <group>
```

To find the resource group's service API definitions, the `generate-service-api-code` command reads the `swagger.json` file. From those it produces a C++ header file that builds a Lumberyard component. That header file carries the name `<group>ClientComponent.h`.

Where the header file ends up hinges on whether *<group>* points at a cloud gem or at a project-defined resource group.

**Generated Component Header File Locations**

| Parameter Type | Header File Location |
| --- | --- |
| cloud gem | Gems<gem>\Code\AWS\ServiceApi |
| resource group | Code<game>\AWS<group>\ServiceAPI |

### Component Header File Accessibility

In a gem's case, the generated header file's default spot keeps it inaccessible from outside that gem. As a rule, a cloud gem keeps its service API private and surfaces its behavior through its own custom component. Should you want to open the cloud gem's API directly to other gems or to game code, move that generated header into the `Code\Include` directory of the gem.

**Notes**
+ To put the generated client to work, list the generated file in your gem or project's WAF file list, then [build the gem or project](game-build-intro.md).
+ The generated client component lets you fire the API from C++ or Lua. The [ Calling a Game API](cloud-canvas-cgf-service-api-calling-apis.md) topic has more.
+ For sample code, consult [Generated Game Client Code Example](cloud-canvas-cgf-service-api-generated-game-client-code-example.md).
