# HttpClientComponentRequestBus: HttpClientComponentRequestBus, MakeHttpRequest

<a id="source-httpclientcomponentrequestbus"></a> <a id="source-makehttprequest"></a>

Supplies the services for issuing HTTP requests.

### MakeHttpRequest

Issues an HTTP request.

**Syntax**

```
void MakeHttpRequest(AZStd::string url, AZStd::string method, AZStd::string jsonBody)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| url | AZStd::string | The URL being requested. |
| method | AZStd::string | Which HTTP method the request uses. |
| jsonBody | AZStd::string | The request's JSON body. |
