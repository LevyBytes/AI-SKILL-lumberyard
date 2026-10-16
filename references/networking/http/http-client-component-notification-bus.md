# HttpClientComponentNotificationBus: HttpClientComponentNotificationBus, OnHttpRequestSuccess, OnHttpRequestFailure

<a id="source-httpclientcomponentnotificationbus"></a> <a id="source-onhttprequestsuccess"></a> <a id="source-onhttprequestfailure"></a>

Handles the events for Http requests.

### OnHttpRequestSuccess

Signals that an HTTP request went through successfully.

**Syntax**

```
void OnHttpRequestSuccess(int responseCode, AZStd::string responseBody)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| responseCode | int | The response code. |
| responseBody | AZStd::string | The response's body. |

### OnHttpRequestFailure

Dispatched whenever an HTTP request did not succeed.

**Syntax**

```
void OnHttpRequestFailure(int responseCode)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| responseCode | int | The response code. |
