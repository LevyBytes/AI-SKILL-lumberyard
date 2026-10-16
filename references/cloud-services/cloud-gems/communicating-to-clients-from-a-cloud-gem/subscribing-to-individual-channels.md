# Communicating to Clients from a Cloud Gem

<a id="source-subscribing-to-individual-channels"></a> <a id="source-unsubscribing-from-a-channel"></a> <a id="source-disconnecting"></a> <a id="source-create-a-message-handler"></a> <a id="source-in-lua"></a> <a id="source-in-c"></a>

To subscribe by hand, call the `RequestSubscribeChannel` function and pass the channel's name in the `channelName` parameter, as shown below.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestSubscribeChannel(channelName)         
```

**Note**
If you set the `CommunicationChannel` property back in the [channel definitions step](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-creating.md#cloud-canvas-cloud-gem-web-communicator-creating-define-broadcast-andor-private-channels) (meaning you're working with a base channel), supply that value as the `channelName` parameter.

#### Unsubscribing from a Channel

To drop a channel, call the `RequestUnsubscribeChannel` function and pass the channel's name in the `channelName` parameter, as shown below.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestUnsubscribeChannel(channelName)         
```

### Disconnecting

To disconnect, call the `RequestDisconnect` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestDisconnect()       
```

### Create a Message Handler

Once the client is subscribed to one or more channels, build a message handler to process whatever Web Communicator sends.

#### In Lua

In Lua, within an `OnActivate` call, open an EBus connection that listens for Web Communicator updates:

```
if CloudGemWebCommunicatorUpdateBus ~= nil then
    Debug.Log("Listening for communicator updates")
    self.communicatorUpdateBus = CloudGemWebCommunicatorUpdateBus.Connect(self, WebCommunicator.ModuleEntity)
else
    Debug.Log("Web Communicator not found")
end
```

After that, define your message handler, like the example below.

```
function DynamicContentTest:MessageReceived(channelName, messageData)
    if self:IsDynamicContentUpdate(channelName) then
        Debug.Log("DynamicContent update received: " .. messageData)
        DynamicContentRequestBus.Event.HandleWebCommunicatorUpdate(DynamicContent.ModuleEntity, messageData)
    end
end
```

For a sample Lua script, see `lumberyard_version\dev\CloudGemSamples\Scripts\CommunicatorSample.lua`.

#### In C++

In C++, declare a component handler class along these lines:

```
class SomeHandler
    : public CloudGemWebCommunicator::CloudGemWebCommunicatorUpdateBus::Handler
{
public:
    void Activate()
    {
        BusConnect();
    }
    void Deactivate()
    {
        BusDisconnect();
    }
    void ConnectionStatusChanged(const AZStd::string& connection) override {}
    void MessageReceived(const AZStd::string& channelName,
        const AZStd::string& channelMessage) override
    {
        // Dispatch the message to the owning game system here.
    }
    void RegistrationStatusChanged(const AZStd::string& status) override {}
    void SubscriptionStatusChanged(const AZStd::string& channel,
        const AZStd::string& status) override {}
};
```


Prerequisites: [owning section or bus context](optional-define-broadcast-and-or-private-channels.md).
