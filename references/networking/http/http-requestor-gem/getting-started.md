# HttpRequestor Gem

<a id="source-httprequestor-gem"></a> <a id="source-httprequestor-gem-1"></a> <a id="source-getting-started"></a> <a id="source-c-api-using-ebus_event"></a> <a id="source-addrequest-addrequestwithheaders-addrequestwithheadersandbody"></a> <a id="source-syntax"></a> <a id="source-parameters"></a> <a id="source-json-request-callback"></a>

The HttpRequestor gem lets you fire off asynchronous HTTP/HTTPS requests and receive the data back through a callback function you supply. Communication runs over the EBus, and every request it handles is asynchronous. For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**Note**
Only Windows supports this feature, and it takes the place of `CryAction::HttpRequest`.

**Topics**
+ [Getting Started](getting-started.md#source-getting-started)
+ [C++ API Using `EBUS_EVENT`](getting-started.md)
+ [Example](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/http-requestor-gem.md#http-requestor-gem-example)

### Getting Started

Before you can use the HttpRequestor gem, you have to enable it for your project.

**To enable the HttpRequestor gem**

1. In the [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md), select your project, and then click **Enable Gems**.

1. In the list of gems, select the check box next to **HttpRequestor**.

1. Click **Save**.

1. Enter the following command to build your project.

```
   lmbr_waf configure
```

### C++ API Using `EBUS_EVENT`

The HttpRequestor gem splits its APIs into two groups — one for adding requests and another for adding text requests.

### AddRequest, AddRequestWithHeaders, AddRequestWithHeadersAndBody

The `AddRequest`, `AddRequestWithHeaders`, and `AddRequestWithHeadersAndBody` APIs let you fire generic HTTP requests at any website and get the returned data back as JSON. Whatever data comes back lands in the `callback` parameter.

#### Syntax

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus,AddRequest, URI, method, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddRequestWithHeaders, URI, method, headers, callback)
```

```
EBUS_EVENT(HttpRequestor::HttpRequestorRequestBus, AddRequestWithHeadersAndBody, URI, method, headers, body, callback)
```

Every add request method needs a URI, a method, and a callback.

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

### JSON Request Callback

This callback comes back from the `AddRequest`, `AddRequestWithHeaders`, and `AddRequestWithHeadersAndBody` methods.

```
void Callback(const Aws::Utils::Json::JsonValue& json, Aws::Http::HttpResponseCode responseCode);
```
