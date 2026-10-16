# HttpRequestor Gem: Parameters, AddTextRequest, AddTextRequestWithHeaders, AddTextRequestWithHeadersAndBody, Syntax, Text Request Callback, Example

<a id="source-parameters-1"></a> <a id="source-addtextrequest-addtextrequestwithheaders-addtextrequestwithheadersandbody"></a> <a id="source-syntax-1"></a> <a id="source-parameters-2"></a> <a id="source-text-request-callback"></a> <a id="source-parameters-3"></a> <a id="source-example"></a>

****

| Parameter | Type | Description |
| --- | --- | --- |
| json | Aws::Utils::Json::JsonView | The JSON object. The life span of this object is valid only during the scope of the callback. |
| responseCode | Aws::Http::HttpResponseCode | The HTTP response code. |

Return: No return value.

### AddTextRequest, AddTextRequestWithHeaders, AddTextRequestWithHeadersAndBody

The `AddTextRequest`, `AddTextRequestWithHeaders`, and `AddTextRequestWithHeadersAndBody` APIs let you fire a generic HTTP request at any website and get the returned data back as a text string. Whatever data comes back lands in the `callback` parameter.

#### Syntax

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddTextRequest, URI, method, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddTextRequestWithHeaders, URI, method, headers, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddTextRequestWithHeadersAndBody, URI, method, headers, body, callback)
```

Every add text request method needs a URI, a method, and a callback.

#### Parameters

****

| Parameter | Type | Description |
| --- | --- | --- |
| URI | AZStd::String | The fully qualified web address, in the following format: scheme:[//[user:password@]host[:port]][/]path[?query][#fragment] |
| method | Aws::Http::HttpMethod | The method type. The following values are supported: `HTTP_GET`, `HTTP_POST`, `HTTP_DELETE`, `HTTP_PUT`, `HTTP_HEAD`, and `HTTP_PATCH`. |
| callback |  | This function is called when the HTTP request is completed. The response body and code are present in the callback. |
| headers | HttpRequestor::Headers | The list of header fields for the HTTP request. |
| body | AZStd::String | Optional body to send with the request. |

Return: No return value.

### Text Request Callback

This callback comes back from the `AddTextRequest`, `AddTextRequestWithHeaders`, `AddTextRequestWithHeadersAndBody` methods.

```
void Callback(const AZStd::string& response, Aws::Http::HttpResponseCode responseCode);
```

#### Parameters

****

| Parameter | Type | Description |
| --- | --- | --- |
| response | AZStd::string& | The text returned from the server. The life span of this object is valid only during the scope of the callback. |
| responseCode | Aws::Http::HttpResponseCode | The HTTP response code. |

Return: No return value.

### Example

The example requests the caller’s public address through HttpRequestor’s JSON callback. Enable the HttpRequestor gem first; copy any response values needed after the callback returns.

```cpp
#include <HttpRequestor/HttpRequestorBus.h>

void RequestPublicAddress()
{
    EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddRequest,
        "https://httpbin.org/ip", Aws::Http::HttpMethod::HTTP_GET,
        [](const Aws::Utils::Json::JsonView& json,
           Aws::Http::HttpResponseCode code)
        {
            if (code == Aws::Http::HttpResponseCode::OK)
            {
                const auto address = json.GetString("origin");
                // Consume or copy address here; the response belongs to this callback.
            }
        });
}
```


Prerequisites: [owning command, object or section context](getting-started.md).

The callback type here follows the archived engine at commit `413ecaf24d7a534801cac64f50272fe3191d278f`; older guide text names JsonValue instead. Match the installed HttpTypes.h.
