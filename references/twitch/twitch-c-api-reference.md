# Twitch C\+\+ API Reference

<a id="source-twitch-c-api-reference-twitchapinotifybus-twitchapirequestbus-engaging-broadcasters-and-viewers-on-twitch-"></a> <a id="source-overview"></a> <a id="source-twitch-c-api-reference"></a> <a id="source-twitch-c-api-reference-1"></a>

Two EBus's in Lumberyard stand in for the Twitch API and its RESTful functions:
+ **TwitchApiRequestBus**
+ **TwitchApiNotifyBus**

**Note**
On the legacy Twitch v5 Gem, those EBus's are instead the **TwitchRequestBus** and the **TwitchNotifyBus**.

The EBus is the interface through which RESTful requests reach the Twitch API. Every function in the [Twitch API Reference] has a matching call on the `TwitchApiRequestBus` that queues up an HTTP request. Beyond those, the Twitch API Gem adds further EBus functions, detailed in the sections that follow.

For background on working with event buses in Lumberyard, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

Every call you make on the `TwitchApiRequestBus` produces a response that you can subscribe and listen to over the `TwitchApiNotifyBus`. Since the calls run asynchronously, there is no guarantee the responses come back in the order you sent them. A typical response carries this data:
+ a unique `TwitchApi::ReceiptId`
+ a `TwitchApi::ResultCode`
+ data from the JSON response

Matching a response to its request is a matter of comparing the `ReceiptId` on your requests against the `ReceiptId` on the responses.

Whether the call succeeded comes down to whether `result.m_result` equals `ResultCode::Success`.

You will find the requested data in `result.m_value.m_data`. Parsing the JSON that the Twitch API returns into these data structs is handled by the TwitchApi Gem. Lumberyard's BehaviorContext also reflects these structs, making them fully usable from Lua and ScriptCanvas. Keep in mind the structs do not always mirror the JSON response format Twitch returns; some have been compacted to cut down on layers.

Example handler for **GetExtensionAnalytics**.

```
void OnGetExtensionAnalytics(const ExtensionAnalyticsResult& result) override
{
    // Check to see if this is the response we're looking for.
    if( result.GetId() == sentRequest.GetID() )
    {
        // Display Extension Analytics info. Note this call can return multiple results.
        cout << "Request Twitch Extension Analytics Info" << endl;
        if(result.m_result == TwitchApi::ResultCode::Success)
        {
            // Iterate through all results
            for (const TwitchApi::ExtensionAnalyticsDatum& datum : result.m_value.m_data)
            {
                cout << " Extension Id   : " << datum.extension_id << endl;
                cout << " Type           : " << datum.type << endl;
                cout << " URL            : " << datum.url << endl;
                cout << " Started-At Time: " << datum.started_at << endl;
                cout << " Ended-At Time  : " << datum.ended_at << endl;
            }
        }
        else
        {
            cout << "Failed Result: " << result.m_result << endl;
        }
    }
}
```

The JSON response delivered by the Twitch API is what fills out `ExtensionAnalyticsResult`. That JSON response would have looked like this:

```
{
   "data": [
      {
         "extension_id": "abcdefg",
         "URL": "https://my.twitch.test/123",
         "type": "overview_v1",
         "date_range": {
            "started_at": "2018-04-30T00:00:00Z",
            "ended_at": "2018-05-01T00:00:00Z"
         }
      }
   ]
}
```

Notice the JSON nests `started_at` and `ended_at` inside the `date_range` object. For this call the TwitchApi Gem flattens the response struct by dropping `date_range` and sitting `started_at` and `ended_at` alongside the remaining data. By design, the TwitchApi Gem aims to keep structs as slim as it can, so any given response struct can be a trimmed-down take on the JSON response.

**Topics**
+ [TwitchApiRequestBus](twitch-api-request-bus/set-application-id.md)
+ [TwitchApiNotifyBus](twitch-api-notify-bus/app-access-token-notify.md)
