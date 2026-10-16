# Examining the Generated Game Client Code: Examining the Generated Game Client Code



Further detail on the generated game client code example from the previous section is laid out in the table below. The location in the code that each comment refers to is given by the line numbers.

****

| **Line Number** | **Description** |
| --- | --- |
| 24, 25 | The API's C++ namespace. It is invariably &lt;resource-group-name&gt;::ServiceApi. |
| 56, 75, 110, 124 | As the swagger file defines it, the PutAdminMessageReturnType struct holds the PUT operation's return data. Here that turns out to be an empty object carrying no properties. |
| 67, 92, 112, 137 | Serializing PutAdminMessageReturnType objects into JSON text is handled by the generated WriteJson method. Sending the data to the service requires JSON form. Each type definition in the swagger.json file gets a comparable function. |
| 150 | A class carrying information shared across all of the service's requests is defined by the CLOUD_GEM_SERVICE macro. |
| 152 | Initialization of the generated component triggers the `Configure` function. Drop code into this function to alter the service's default configuration. The snippet below, for instance, lengthens the timeout on `GetServiceStatus` requests. See the configuration example below. Regenerating the client wipes out whatever changes you made to the `Configure` method. |
| 157, 202 | Each operation declared in the swagger.json file gets a Request class such as PutAdminMessagesRequest. The HTTP method and path used to issue the request are wrapped up in that class. The class's Parameters struct lays out the fields for each request parameter the swagger file names. |
| 200, 240 | API requests are run asynchronously by the Lumberyard job system. The CloudGemFramework::ServiceRequestJob class does this work, specialized by the PutAdminMessagesRequest class declared earlier. An alias for that type is created by the C++ using statement. |
| 243 | Defines the CloudGemMessageOfTheDayNotifications EBus that fires once a request has finished. A success and an error notification method are each defined for every operation named in the swagger.json file. |
| 291 | Defines a handler (BehaviorCloudGemMessageOfTheDayNotificationBusHandler) on the notification EBus that relays notifications onward to Lua code. |
| 340 | Defines an EBus (CloudGemMessageOfTheDayRequestBus) that kicks off requests. |
| 344 | Defines a class (CloudGemMessageOfTheDayResponseHandler) that deals with responses. Out of the box, responses are routed to the notification EBus defined earlier. |
| 374 | Defines a client component (CloudGemMessageOfTheDayClientComponent) that draws on the request job classes PutAdminMessagesRequest (line 157) and GetAdminMessagesRequest (line 202) to build the request EBus handler BehaviorCloudGemMessageOfTheDayNotificationBusHandler (line 291). |

## Service timeout configuration

Use this when the full generated client includes `GetServiceStatusRequestJob`. The bundled two-operation client omits that operation. Regenerating a client overwrites custom configuration.

```cpp
void Configure()
{
    GetServiceStatusRequestJob::GetDefaultConfig()->requestTimeoutMs = 20000;
}
```
