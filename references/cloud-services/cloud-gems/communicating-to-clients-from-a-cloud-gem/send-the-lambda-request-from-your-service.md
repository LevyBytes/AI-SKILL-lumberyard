# Communicating to Clients from a Cloud Gem

<a id="source-3-send-the-lambda-request-from-your-service"></a> <a id="source-broadcasting-a-message"></a> <a id="source-sending-a-message-directly-to-a-client"></a> <a id="source-4-handle-the-response-on-the-client"></a> <a id="source-requesting-a-connection"></a> <a id="source-requesting-a-registration"></a> <a id="source-subscribing-to-channels"></a> <a id="source-subscribing-to-all-channels"></a>

For your cloud gem to deliver a message to one or more clients, its Lambda code calls the Web Communicator. That call carries the message you want to either broadcast to many clients or hand to a single user.

To begin, inside the Python module you'll be making the messaging request from, add the following import statements.

```
import cgf_lambda_settings
import cgf_service_client
```

### Broadcasting a Message

For a broadcast, call the *__send_communicator_broadcast* function and hand the message text to the `message` parameter, as shown below.

```
def __send_communicator_broadcast(message):
    interface_url = cgf_lambda_settings.get_service_url("CloudGemWebCommunicator_sendmessage_1_0_0")
    if not interface_url:
        print('Messaging interface not found')
        return

    client = cgf_service_client.for_url(interface_url, verbose=True, session=boto3._get_default_session())
    result = client.navigate('broadcast').POST({"channel": "CloudGemDynamicContent", "message": message})
```

### Sending a Message Directly to a Client

To deliver a message straight to one client, call the *__send_communicator_direct* function. Just as before, pass the message text through the `message` parameter, but this time also name the specific client in the `client_id` parameter.

```
def __send_communicator_direct(message, client_id):
    interface_url = cgf_lambda_settings.get_service_url("CloudGemWebCommunicator_sendmessage_1_0_0")
    if not interface_url:
        print('Messaging interface not found')
        return

    client = cgf_service_client.for_url(interface_url, verbose=True, session=boto3._get_default_session())
    result = client.navigate('send', client_id).POST({"channel": "CloudGemDynamicContent", "message": message})
```

### 4. Handle the Response on the Client

To process the response on the client, subscribe to Web Communicator messages either manually or automatically, then build a handler that deals with the messages as they arrive.

### Requesting a Connection

For a connection request, call the `RequestConnection` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestConnection("connection_type")       
```

For *connection_type*, pass either `WEBSOCKET` or `OPENSSL`.

### Requesting a Registration

For a registration request, call the `RequestRegistration` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestRegistration("connection_type")
```

For *connection_type*, pass either `WEBSOCKET` or `OPENSSL`.

### Subscribing to Channels

The `RequestChannelList` function lets you request and subscribe to whichever channels the client listens on.

#### Subscribing to All Channels

To request and subscribe to every channel the client needs, call the `RequestChannelList` function.

```
CloudGemWebCommunicatorRequestBus.Broadcast.RequestChannelList()         
```

Subscribing to channels one at a time is also possible, but the `RequestChannelList` function is simpler and is the approach you should treat as standard.


Prerequisites: [owning section or bus context](optional-define-broadcast-and-or-private-channels.md).
