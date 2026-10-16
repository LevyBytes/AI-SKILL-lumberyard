# Web Communicator Cloud Gem

<a id="source-web-communicator-cloud-gem-web-communicator-cloud-gem-portal-testing-the-web-communicator-cloud-gem-web-communicator-cloud-gem-service-api"></a> <a id="source-overview"></a> <a id="source-web-communicator-cloud-gem"></a> <a id="source-web-communicator-cloud-gem-1"></a> <a id="source-publishing-messages"></a> <a id="source-user-id-and-status-table"></a> <a id="source-connection-types"></a> <a id="source-websocket-connections"></a> <a id="source-openssl-connections"></a> <a id="source-aws-iot-pricing"></a>

The Web Communicator cloud gem lets you notify the clients, editors, or servers connected to your game about events raised by other cloud gems. Those clients, editors, or servers can then respond, for example by refreshing themselves, with no need to restart or to poll AWS services for changes.

The diagram below illustrates how the Web Communicator cloud gem ties cloud gems such as Dynamic Content to the recipients of the events.

Illustration: Web Communicator connects cloud gems to game clients, editors, or servers ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator.md)).

Cloud gems like Dynamic Content route their events over Lumberyard's [cross-gem communication system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cross-gem-communication.md) to the Web Communicator cloud gem. From there, the Web Communicator cloud gem relays the event to the client by way of [AWS IoT], which holds a persistent socket connection open to the client. Your game can ride this communication channel to tell the client that fresh content exists. The client is then free to pull down the new content or update itself however it needs to.

**Note**
Publishing and receiving from your game client, editor, or server are both possible. To hold down potential cost, though, every channel defaults to receive-only.

### Publishing Messages

Messages can go out straight through AWS IoT, or you can route them through the Web Communicator API first so they're validated. Each path suits a different case:
+ **Directly through AWS IoT** – Suited to traffic between trusted parties, such as editor to editor.
+ **Web Communicator API** – Suited to game-client messages that must be validated before they're published.

### User ID and Status Table

The Web Communicator cloud gem backs a simple DynamoDB table that keeps the Amazon Cognito Identity and status of each registered user. Portal requests to list users and change their status are handled by the gem. Flipping a user's status to "banned" strips that user's AWS IoT policy and blocks the user from connecting or getting any further messages.

### Connection Types

The Web Communicator cloud gem works over either [WebSocket] or [OpenSSL] connections.

### WebSocket Connections

By default, Web Communicator relies on WebSocket connections together with [Amazon Cognito] identities. Those WebSocket connections, which run [Message Queuing Telemetry Transport (MQTT)] clients along with AWS Signature Version 4, bind the AWS IoT policy to the user's Amazon Cognito Identity. AWS Signature Version 4 itself is the protocol used to authenticate inbound API requests sent to AWS services over WebSocket connections. For more information, see [Authenticating Requests (AWS Signature Version 4)] in the *AWS General Reference*.

For samples of Amazon Cognito and AWS IoT policies that Web Communicator creates, see [Web Communicator Cloud Gem Authentication and AWS Policies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-policies.md).

### OpenSSL Connections

OpenSSL connections, the kind typically used with embedded devices, run on the MQTT protocol and authenticate with certificates. With an OpenSSL connection, every device carries its own certificate plus a private key, and those secure the encrypted exchanges.

Generating the certificates and keys OpenSSL needs can be done from the [Web Communicator Cloud Gem Portal](web-communicator-cloud-gem-portal/prerequisites.md). Once those certificates and keys are placed in the `@user@\certs\aws` directory, the client is able to connect over OpenSSL. The Web Communicator service then attaches the right policy to the certificate. Finally, the certificate and private key come back to the client and are cached there.

**Note**
Out of the box, only WebSocket connections may be registered straight from the client. You can adjust this in the `client_request.py` `request_registration` call.

### AWS IoT Pricing

AWS IoT charges for connectivity by the million minutes of connection or per device per year. Messages are billed per million, with the rate falling as volume rises. For more information, see [AWS IoT Core Pricing].

**Topics**
+ [Publishing Messages](web-communicator-cloud-gem.md)
+ [User ID and Status Table](web-communicator-cloud-gem.md)
+ [Connection Types](web-communicator-cloud-gem.md)
+ [AWS IoT Pricing](web-communicator-cloud-gem.md)
+ [Web Communicator Cloud Gem Portal](web-communicator-cloud-gem-portal/prerequisites.md)
+ [Testing the Web Communicator Cloud Gem](testing-the-web-communicator-cloud-gem/prerequisites.md)
+ [Communicating to Clients from a Cloud Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-creating.md)
+ [Web Communicator Cloud Gem Authentication and AWS Policies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-policies.md)
+ [Web Communicator Cloud Gem Service API](web-communicator-cloud-gem-service-api/general-requests.md)
