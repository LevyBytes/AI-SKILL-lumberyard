# Communicating to Clients from a Cloud Gem

<a id="source-communicating-to-clients-from-a-cloud-gem"></a> <a id="source-communicating-to-clients-from-a-cloud-gem-1"></a> <a id="source-1-optional-define-broadcast-andor-private-channels"></a> <a id="source-2-add-the-web-communcator-service-interface-id-to-your-gems-resource-templatejson-file"></a>

When your cloud gem needs to push messages into the Web Communicator service, it can ride either the default channel the Web Communicator cloud gem ships with or a channel you've defined yourself. Web Communicator can check the message type and pass it along to AWS IoT, which then distributes it to one or more clients.

**Note**
Since the originator of a cross-gem request can't be identified, any cloud gem is free to ask to broadcast on any valid channel. With that in mind, weigh the behavior of every gem in your project that uses [cross-gem communication].

To get your cloud gem pushing events through Web Communicator out to connected clients, work through these steps:

[1. (Optional) Define Broadcast and/or Private Channels](optional-define-broadcast-and-or-private-channels.md)

[2. Add the Web Communcator Service Interface ID to Your Gem's resource-template.json File](optional-define-broadcast-and-or-private-channels.md)

[3. Send the Lambda Request from Your Service](send-the-lambda-request-from-your-service.md)

[4. Handle the Response on the Client](send-the-lambda-request-from-your-service.md)

### 1. (Optional) Define Broadcast and/or Private Channels

If you like, you can declare channels of your own in your cloud gem's `lumberyard_version\dev\Gems\gem_name\AWS\resource-group-settings.json` file. A channel is made up of a unique name, a type (`BROADCAST` or `PRIVATE`), and an optional `CommunicationChannel`. To cut down on how many subscriptions the server needs, the communication channel system lets a channel piggyback on a base channel by embedding the real channel name inside the message. When other cloud gems broadcast their events as [EBus](../../../engine-apis/reflection-and-serialization/behavior-context/enums.md) events, that channel name travels inside the message and is parsed out on the client.

To set up broadcast and/or private channels, add them under the `GemSettings`, `CloudGemWebCommunicator`, `Channels` section of your cloud gem's `resource-group-settings.json` file. The example below comes from the [Dynamic Content](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md) cloud gem.

```
{
    "GemSettings":
    {
        "CloudGemWebCommunicator":
        {
            "Channels":
            [
                 {
                      "Name": "CloudGemDynamicContent",
                      "Types": ["BROADCAST","PRIVATE"],
                      "CommunicationChannel": "CloudGemWebCommunicator"
                 }
            ]
       }
    }
}
```

Here is what the relevant fields mean.

****

| Property | Description |
| --- | --- |
| Name | Sets the channel's name. |
| Types | Which channel type to turn on. Valid choices are BROADCAST, PRIVATE, or both. |
| CommunicationChannel | The name of the base WebCommunicator channel (for example, CloudGemWebCommunicator). For efficiency, the channel that truly carries the message is folded into this base channel. The name of the carried channel (here, CloudGemDynamicContent) rides inside the message itself. On the client side, Lumberyard transparently unpacks that name for the EBus handler. |

### 2. Add the Web Communcator Service Interface ID to Your Gem's resource-template.json File

The request API linking your cloud gem to the Web Communicator gem rests on the [cross-gem communication system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cross-gem-communication.md). The interface for the Web Communicator's `broadcast` and `send` API operations is defined in `lumberyard_version\dev\Gems\CloudGemWebCommunicator\AWS\api-defintion\sendmessage_1_0_0.json`.

For your cloud gem's service Lambda function to be able to call this interface, add an `InterfaceID` property to the `lumberyard_version\dev\Gems\gem_name\AWS\resource-template.json` file.

Within the `ServiceLambdaConfiguration` section, beneath `Properties`, insert a `Services` entry like the one below.

```
"Services": [
    {
        "InterfaceId": "CloudGemWebCommunicator_sendmessage_1_0_0",
        "Optional": "True"
     }
]
```

**Note**
Should you count on the Web Communicator always being there, set the `Optional` property to `False`.

For more information, see the [Using an Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cross-gem-communication.md#cloud-canvas-cgf-service-api-cross-gem-communication-using-an-interface) section of the cross-gem communication topic.
