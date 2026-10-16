# Making HTTP Requests Using the Cloud Gem Framework: Making HTTP Requests Using the Cloud Gem Framework, Getting HTTP Responses Using Script

<a id="source-making-http-requests-using-the-cloud-gem-framework"></a> <a id="source-making-http-requests-using-the-cloud-gem-framework-1"></a> <a id="source-getting-http-responses-using-script"></a>

****

| --- |
| Both the Cloud Gem Framework and these docs are preview material and may still change. |

C++ classes and EBus interfaces for running HTTP requests through the `AZ::Job` system come with the Cloud Gem Framework Gem. With this capability, your game client can pull data over HTTP from a public API such as Twitter or from a custom one. As an example, your game might fire HTTP requests at Twitter to find out who is tweeting about it.

**To enable your game code to make HTTP requests**

1. Open the [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md) and, for your project, turn on the **Cloud Canvas Common** plus the **Cloud Gem Framework** gems.

1. In Lumberyard Editor, open **Entity Inspector** and choose **Add Component**.

1. Out of the **Cloud Gem Framework** section, attach the **HttpClientComponent** to an entity in your scene.

1. Fire HTTP requests from your game code through one of these approaches:
   + Attach a Lua script component to your entity and add code modeled on the sample below.

```lua
     local url = "https://example.com"
     local http_method = "GET"
     local json_body = "{}"
     HttpClientComponentRequestBus.Event.MakeHttpRequest(self.entityId, url, http_method, json_body)
```

   + From C++, lean on Lumberyard's [EBus](../../../engine-apis/reflection-and-serialization/behavior-context/enums.md), as the sample below shows.

```cpp
#include <CloudGemFramework/HttpClientComponent.h>

void RequestFromEntity(AZ::EntityId entityId)
{
    EBUS_EVENT_ID(entityId, CloudGemFramework::HttpClientComponentRequestBus,
        MakeHttpRequest, "https://example.com", "GET", "{}");
}
```

   + From C++, reach for `HttpRequestJob`, as the sample below shows.

```cpp
#include <CloudGemFramework/HttpRequestJob.h>

void RequestExample()
{
    using Job = CloudGemFramework::HttpRequestJob;
    auto* job = aznew Job(true, Job::GetDefaultConfig());
    job->SetCallbacks(
        [](const AZStd::shared_ptr<Job::Response>& response)
        {
            // Consume response->GetResponseCode() and response->GetResponseBody().
        },
        [](const AZStd::shared_ptr<Job::Response>& response)
        {
            // Report a transport or service failure; response can be null.
        });
    job->SetUrl("https://example.com");
    job->SetMethod("GET");
    job->Start();
}
```


### Getting HTTP Responses Using Script

For your script to receive an HTTP request's reply, give its class an `HttpClientComponentNotificationBus`, like the sample below.

```
function httpClientUsageExample:OnActivate()
    self.notificationHandler = HttpClientComponentNotificationBus.Connect(self, self.entityId);
end
```

After that, your script class has to supply the `HttpClientComponentNotificationBus` functions `OnHttpRequestSuccess` `and OnHttpRequestFailure`, as the sample below shows.

```
function myscript:OnHttpRequestSuccess(responseCode, responseBody)
    Debug.Log("HTTP RESPONSE -- " .. responseCode);
    Debug.Log("HTTP BODY -- " .. responseBody);
end

function myscript:OnHttpRequestFailure(errorCode)
    Debug.Log("HTTP Error-- " .. errorCode);
end
```


The job example targets the archived engine header at commit `413ecaf24d7a534801cac64f50272fe3191d278f`: it uses `SetCallbacks`, `SetMethod` and a response object. Enable the Cloud Gem Framework and Cloud Canvas Common gems. The entity example addresses the entity that owns HttpClientComponent; the job example needs no component. Replace the example URL with your endpoint.
