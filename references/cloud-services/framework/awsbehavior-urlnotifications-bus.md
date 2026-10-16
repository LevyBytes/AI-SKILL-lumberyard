# AWSBehaviorURLNotificationsBus: AWSBehaviorURLNotificationsBus, StringMap Class

<a id="source-awsbehaviorurlnotificationsbus"></a> <a id="source-stringmap-class"></a>

The methods below belong to the `AWSBehaviorURLNotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void OnError(string error) | Fires if the URL could not be decoded. The error parameter holds the reasons it failed. |
| void OnSuccess(string result) | Fires if the URL was decoded successfully. The result parameter holds the decoded string. |

### StringMap Class

A plain mapping of string key–value pairs. Although the `StringMap` class turns up most often alongside the HTTP `Get` class, it is handy for general string map work too.

**Properties**

| Property | Description |
| --- | --- |
| map | Holds a string map handed over by another method for parsing. |

**Methods**

| Method | Description |
| --- | --- |
| void Clear() | Empties every key–value pair out of the map. |
| int GetSize() | Returns how many key–value pairs the map currently holds. |
| string GetValue(string key) | Returns the value at the named key. When that key isn't present, returns an empty string and leaves the key out of the map. |
| boolean HasKey(string key) | Returns true when the map holds the named key. |
| void LogToDebugger() | Prints every key–value pair to the console. |
| void RemoveKey(string key) | Drops the key–value pair matching the named key from the map. When the named key isn't there, it fails quietly without an error. |
| void SetValue(string key, string value) | Sets the named key to the named value. When the key is absent, the key–value pair is added; when it already exists, its current value is replaced with the named value. |

There is no corresponding EBus handler for the `StringMap` class.
