# AWSBehaviorHTTPNotificationsBus: AWSBehaviorHTTPNotificationsBus, JSON Class, AWSBehaviorURL Class

<a id="source-awsbehaviorhttpnotificationsbus"></a> <a id="source-json-class"></a> <a id="source-awsbehaviorurl-class"></a>

The methods below belong to the `AWSBehaviorHTTPNotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void OnSuccess(string resultBody) | Fires when the GET operation succeeds. The resultBody parameter holds the request response body. |
| void OnError(string errorBody) | Fires when the GET operation fails. The errorBody parameter holds the error body. |
| void GetResponse(int responseCode, StringMap headerMap, string contentType, string responseBody) | Fires once the request comes back with a response. The parameters carry the following: `responseCode` – The HTTP response code. `headerMap` – Holds all of the header information and can be handed off to a [StringMap](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-aws-behavior-context-reflections.md#cloud-canvas-cgf-aws-behavior-context-reflections-stringmap-class) `map` property. `contentType` – Holds the MIME content type of the response data. `responseBody` – Holds the response data as a string. |

### JSON Class

Walks and parses JSON data. This class reads JSON but does not write it. For writing JSON, fall back on the string utilities your chosen language provides.

A few languages offer no iterator support for JSON. To get around that, the `JSON` class keeps a current value state that it updates as it walks the tree of JSON data. Because that data breaks down into objects and arrays, this current value resolves either to whatever sits under the active object key or to whatever occupies the position you're at within the array. For examples, look at the sample code in the `\dev\CloudGemSamples\Scripts\AWSBehaviorJSONTest.lua` file.

The `JSON` class carries no properties. Its methods are listed in the table below.

**Methods**

| Method | Description |
| --- | --- |
| int EnterArray() | When the current value is an array, makes its first element the current value and returns how many elements the array holds. |
| void EnterObject(string key) | When the current value is an object, makes the value at the named key the current value. |
| void ExitArray() | When the current value was set through EnterArray, restores the current value to the array entered before that EnterArray call. |
| void ExitCurrentObject() | When the current value was set through EnterObject, restores the current value to the object entered before that EnterObject call. |
| void FromString(string JSONString) | Loads the JSON object from a JSON string. Any parsing errors get logged to the console. |
| boolean GetBoolean() | When the current value is a Boolean, returns that Boolean's value. Otherwise returns false. |
| double GetDouble() | When the current value is a double, returns that double's value. Otherwise returns 0. |
| integer GetInteger() | When the current value is an integer, returns that integer's value. Otherwise returns 0. |
| string GetString() | When the current value is a string, returns that string's value. Otherwise returns an empty string. |
| boolean IsArray() | Returns true only when the current value is an array. |
| boolean IsBoolean() | Returns true only when the current value is a Boolean. |
| boolean IsDouble() | Returns true only when the current value is a double. |
| boolean IsInteger() | Returns true only when the current value is an integer. |
| boolean IsObject() | Returns true only when the current value is an object. |
| boolean IsString() | Returns true only when the current value is a string. |
| void LogToDebugger() | Prints the whole JSON object to the console in human-readable form. |
| boolean NextArrayItem() | Advances the current value to the next array element. Returns false when the current element is the array's last one. |
| string ToString() | Returns the entire JSON object as a string. |

The JSON class carries no corresponding EBus.

### AWSBehaviorURL Class

"URL decode" functionality is what the `AWSBehaviorURL` class provides. It strips any escape characters out of the named URL and returns the result.

**Properties**

| Property | Description |
| --- | --- |
| string URL | The URL to decode. |

**Methods**

| Method | Description |
| --- | --- |
| void Decode() | Decodes the named URL. |
