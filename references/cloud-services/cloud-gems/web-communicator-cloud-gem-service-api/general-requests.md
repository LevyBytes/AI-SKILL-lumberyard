# Web Communicator Cloud Gem Service API

<a id="source-web-communicator-cloud-gem-service-api"></a> <a id="source-web-communicator-cloud-gem-service-api-1"></a> <a id="source-general-requests"></a> <a id="source-get-servicestatus"></a> <a id="source-client-requests"></a> <a id="source-get-clientchannels"></a> <a id="source-post-clientchannel"></a>

The general, client, and portal requests below make up the Web Communicator cloud gem service API. These calls are surfaced on the client by the code in `lumberyard_version\dev\Gems\CloudGemWebCommunicator\Code\AWS\ServiceApi\CloudGemWebCommunicatorClientComponent.*` and are consumed by the Cloud Gem Portal. You don't need to invoke them yourself on the client or in the portal.

[GET /service/status](general-requests.md)

[GET /client/channels](general-requests.md)

[POST /client/channel](general-requests.md)

[GET /client/registration/`{registration_type}`](get-client-registration-registration-type.md)

[GET /portal/channel](get-client-registration-registration-type.md)

[POST /portal/channel](get-client-registration-registration-type.md)

[GET /portal/users](get-client-registration-registration-type.md)

[POST /portal/users](get-client-registration-registration-type.md)

### General Requests

A single request, for fetching service status, sits in the Web Communicator cloud gem service API's general group.

### GET /service/status

Hands back the service's status. Handy for checking that connectivity is working.

### Client Requests

### GET /client/channels

Asks for the list of channels the client can use. Hands back a `ChannelRequestResult` object.

The `ChannelRequestResult` object holds a `ChannelRequestResultArray` object

The `ChannelRequestResultArray` object holds a `ChannelInfo` object.

**ChannelInfo Object**

| Name | Type | Description |
| --- | --- | --- |
| ChannelName | String | Name of the channel to connect to. |
| CommunicationChannel | String | Name of the communication channel. |
| CommunicationType | String | One of RECEIVE, SEND, or BOTH. |
| Subscription | String | Name of the subscription. |

### POST /client/channel

Publishes a message onto a client channel.

A `BroadcastRequest` object serves as the request parameter.

**BroadcastRequest Object**

| Name | Type | Description |
| --- | --- | --- |
| ChannelName | String | The channel to publish onto. |
| Message | String | The message being sent. |
