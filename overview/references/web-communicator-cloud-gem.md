# Web Communicator Cloud Gem, Web Communicator Cloud Gem Portal, Testing The Web Communicator Cloud Gem, Web Communicator Cloud Gem Service Api

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Web Communicator Cloud Gem; Web Communicator Cloud Gem Portal; Testing the Web Communicator Cloud Gem; Web Communicator Cloud Gem Service API.

## Web Communicator Cloud Gem

### Web Communicator Cloud Gem

The Web Communicator cloud gem lets you notify the clients, editors, or servers connected to your game about events raised by other cloud gems. Those clients, editors, or servers can then respond, for example by refreshing themselves, with no need to restart or to poll AWS services for changes.

The diagram below illustrates how the Web Communicator cloud gem ties cloud gems such as Dynamic Content to the recipients of the events.

![[Web Communicator connects cloud gems to game clients, editors, or servers]]

Cloud gems like Dynamic Content route their events over Lumberyard's [cross-gem communication system](cloud-canvas-cgf-service-api-cross-gem-communication.md) to the Web Communicator cloud gem. From there, the Web Communicator cloud gem relays the event to the client by way of [AWS IoT], which holds a persistent socket connection open to the client. Your game can ride this communication channel to tell the client that fresh content exists. The client is then free to pull down the new content or update itself however it needs to.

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

For samples of Amazon Cognito and AWS IoT policies that Web Communicator creates, see [Web Communicator Cloud Gem Authentication and AWS Policies](cloud-canvas-cloud-gem-web-communicator-policies.md).

### OpenSSL Connections

OpenSSL connections, the kind typically used with embedded devices, run on the MQTT protocol and authenticate with certificates. With an OpenSSL connection, every device carries its own certificate plus a private key, and those secure the encrypted exchanges.

Generating the certificates and keys OpenSSL needs can be done from the [Web Communicator Cloud Gem Portal](cloud-canvas-cloud-gem-web-communicator-cgp.md). Once those certificates and keys are placed in the `@user@\certs\aws` directory, the client is able to connect over OpenSSL. The Web Communicator service then attaches the right policy to the certificate. Finally, the certificate and private key come back to the client and are cached there.

**Note**
Out of the box, only WebSocket connections may be registered straight from the client. You can adjust this in the `client_request.py` `request_registration` call.

### AWS IoT Pricing

AWS IoT charges for connectivity by the million minutes of connection or per device per year. Messages are billed per million, with the rate falling as volume rises. For more information, see [AWS IoT Core Pricing].

**Topics**
+ [Publishing Messages](#cloud-canvas-cloud-gem-web-communicator-publishing-messages)
+ [User ID and Status Table](#cloud-canvas-cloud-gem-web-communicator-user-id-and-status-table)
+ [Connection Types](#cloud-canvas-cloud-gem-web-communicator-connection-types)
+ [AWS IoT Pricing](#cloud-canvas-cloud-gem-web-communicator-aws-iot-pricing)
+ [Web Communicator Cloud Gem Portal](cloud-canvas-cloud-gem-web-communicator-cgp.md)
+ [Testing the Web Communicator Cloud Gem](cloud-canvas-cloud-gem-web-communicator-sample-level.md)
+ [Communicating to Clients from a Cloud Gem](cloud-canvas-cloud-gem-web-communicator-creating.md)
+ [Web Communicator Cloud Gem Authentication and AWS Policies](cloud-canvas-cloud-gem-web-communicator-policies.md)
+ [Web Communicator Cloud Gem Service API](cloud-canvas-cloud-gem-web-communicator-service-api.md)

## Web Communicator Cloud Gem Portal

### Web Communicator Cloud Gem Portal

The Web Communicator Cloud Gem Portal is where you administer WebSocket and OpenSSL users, dispatch messages to them, and tune in to messages coming back. OpenSSL users can be created right inside the Cloud Gem Portal, while a WebSocket user is registered from the [CommunicatorSample](cloud-canvas-cloud-gem-web-communicator-sample-level.md) level. Across the channels reachable over WebSocket connections to the AWS IoT service, the Cloud Gem Portal can both broadcast and receive.

### Prerequisites

What this tutorial takes for granted:
+ Your Lumberyard project has **Cloud Gem Web Communicator** turned on.
+ You've already used Lumberyard's Cloud Canvas Resource Manager to stand up a project stack and a deployment stack in AWS.
+ The Cloud Gem Portal is open (from Lumberyard Editor, choose **AWS**, **Open Cloud Gem Portal**).

If those prerequisites aren't met, walk through [Enabling Gems](gems-system-using-project-configurator.md) to add **Cloud Gem Web Communicator** in the Project Configurator. For information on creating a project stack and a deployment stack, see [Tutorial: Getting Started with Cloud Canvas](cloud-canvas-tutorial.md).

To bring up the Web Communicator cloud gem, click **Web Communicator** within the Cloud Gem Portal's **Cloud Gems** pane.

![[The Web Communicator cloud gem]]

Two tabs make up the Web Communicator cloud gem: a **Users** tab for handling users and a **Channel List** tab for dealing with channels.

### Managing Users

Every one of your clients shows up on the **Users** tab. From there you can create and administer users and fire off individual messages to them.

### Creating an OpenSSL User

**To create an OpenSSL user**

1. From the **Users** tab, click **Create OpenSSL User**. The client IDs and GUIDs in the images below have been shortened for privacy.
![[Create an OpenSSL user in the Web Communicator Cloud Gem Portal]]

A prompt asks you to download these three credentials files, which are generated automatically:
   + `webcommunicatorkey.pem`
   + `webcommunicatordevice.pem`
   + `deviceInfo.json`

1. Put those files in the user storage directory `@user@\certs\aws` belonging to your application or platform. On a PC, that directory is `lumberyard_version\dev\Cache\project_name\pc\user\certs\aws`.

After those credential files are generated, the list gains a new OpenSSL user, like the one in the image below.
![[OpenSSL user created in the Web Communicator Cloud Gem Portal]]

### Changing the Status of a Client

**To change the status of a client**

1. Click the **Client ID** you'd like to change.

1. Open the client's drop-down menu and choose **Ban** to ban the user.
![[Choose Ban to ban a user in the Web Communicator Cloud Gem Portal]]

1. To lift a ban, choose **Unban** for a banned user.
![[Choose Unban to unban a user in Web Communicator.]]

### Sending a Message to a Specific Client

**To send a message to a specific client**

1. From the drop-down menu of the client you want to reach, choose **Send Message**.
![[Send a message to a user from the Web Communicator Cloud Gem Portal]]

1. Under **Channel**, pick a cloud gem to send the message on.
![[Choose a cloud gem for Channel in the Web Communicator Cloud Gem Portal]]

1. Type your message into the **Message** box and click **Send Message**.

### Listening to the Messages Sent to a Client

**To listen to the messages sent to a client**

1. Click the ID of the client whose messages you want to monitor.

1. From that client's drop-down menu, choose **Listen**.
![[Choose Listen to monitor the messages from a client]]

### Viewing Current Activity

**To view current activity**

1. On the **Users** tab, click a client's ID.

1. The activity pane lets you send a message, ban the user, or unban the user.
![[Change the status of a user or send messages to the user in the Web Communicator Cloud Gem Portal]]

1. Under **Current Activity**, choose the channel whose messages you want to view.
![[Select a channel in the Web Communicator Cloud Gem Portal]]

Whatever was sent to the client over the chosen channel then appears in the activity pane.

### Working with Channels

The **Channel List** tab lets you review existing channels, send a message on a channel, and listen in on a channel.

### Viewing Existing Channels

**To view existing channels**
+ Click the **Channel List** tab.
![[Click Channel List in the Web Communicator Cloud Gem Portal]]

### Sending a Message Through a Channel

**To send a message through a channel**

1. From the channel's drop-down menu, choose **Send message**.
![[Choose Send message to send a message to a channel in the Web Communicator Cloud Gem Portal]]

A broadcast channel reaches every client. A private channel reaches only one specific client.

1. Under **Client ID**, pick the client to send the message to.
![[Select the client to send a message to in the Web Communicator Cloud Gem Portal]]

1. Type your message into the **Message** box and click **Send Message**.

### Listening to a Channel

**To listen to a channel**
+ Take either of these actions:
  + Click a row in the channels table.
  + From the channel's drop-down menu, choose **Listen**.

Anything sent over the channel then shows up in the **Activity** pane.
![[View messages in the Activity pane in the Web Communicator Cloud Gem Portal.]]

**Note**
To dispatch a message from the **Activity** pane, click **Send Message**.

## Testing the Web Communicator Cloud Gem

### Testing the Web Communicator Cloud Gem

For a quick test of the Web Communicator cloud gem, reach for the CommunicatorSample level that ships with Lumberyard.

### Prerequisites

What this tutorial takes for granted:
+ Your Lumberyard project has both the Web Communicator and Player Account cloud gems turned on (in the [Project Configurator], choose **Cloud Gem Web Communicator** and **Cloud Gem Player Account**).
+ You used the [Cloud Canvas Resource Manager] or the [lmbr_aws command line tool](cloud-canvas-command-line.md) to create the following:
  + A [*project stack*](cloud-canvas-ui-rm-project-stack.md) for your project.
  + A [*deployment*](cloud-canvas-ui-rm-deployments.md) for your project that takes in the **CloudGemWebCommunicator** and **CloudGemPlayerAccount** resource groups.
+ You have an email account on hand for testing.

### Test Workflow Summary

The PlayerAccountSample level, the CommunicatorSample level, and the AWS IoT management console each play a part in the test workflow, as follows:

1. **PlayerAccountSample** – Used to set up a player account (an authenticated identity) for testing. By default, Web Communicator runs on authenticated identities.

1. **CommunicatorSample** – Used to register a WebSocket, connect that WebSocket, and ask for a channel list.

1. **AWS IoT management console** – Used to publish a test message that turns up in the CommunicatorSample level.

### Test Workflow Steps

Each workflow step is spelled out in the sections that follow.

### A. Using PlayerAccountSample to Create a Player Account

Here, the PlayerAccountSample level is what you use to make a player account and sign in with it.

**To create a player account for the test**

1. Walk through [Testing the Player Account Cloud Gem] (steps 1-11) to set up a player account. Verify it by entering the verification code emailed to you.

1. Leaving the PlayerAccountSample level running, sign in to it using the credentials you just made (Testing the Player Account Cloud Gem step 12).

1. Press **ESC** to leave the level.

### B. Using CommunicatorSample to Register and Connect a Websocket

In this part, you register and connect a Websocket capable of receiving messages from AWS IoT.

**To register and connect a Websocket**

1. Within Lumberyard Editor, choose **File**, **Open**.

1. From the **Open a Level** dialog box, pick **CommunicatorSample** and click **Open**. If you're on a launcher and have to restart, your authenticated identity should be picked up at startup.

1. Press **Ctrl+G** to launch the level. It should resemble the image below.
![[The CommunicatorSample level]]

1. Click **Register WebSocket**.
![[Registering a WebSocket]]

The status switches to **Registered**.
![[Registered WebSocket]]

1. Click **Connect WebSocket**.
![[Connecting a WebSocket]]

The status switches to **Connected**.
![[Connected WebSocket]]

1. Click **Request List**.
![[Request channel list]]

Your test channels then appear in the sample level's user interface.
![[The list of communication channels]]

1. Keep the CommunicatorSample level running.

With a WebSocket now registered and connected, you're set to test it.

### C. Using the AWS IoT Management Console to Publish a Test Message

In this part, you fire a test from the AWS IoT console's message tool into the CommunicatorSample level.

**To send a test message to the CommunicatorSample level**

1. Take either of these actions:
   + Press **Alt+Tab** to switch over to your browser.
   + Open a browser on a second computer that has internet access.

1. From your browser, sign in to the [AWS Management Console] using the AWS credentials you used to build your project stack and deployment.

1. Choose **Services**, **Internet of Things**, **IoT Core** to bring up the [AWS IoT] console.

1. In the AWS IoT console's left navigation pane, choose **Test**.
![[Choose Test in the AWS IoT console.]]

1. Scroll down to the **Publish** section at the bottom of the page.
![[Publishing a test message in the AWS IoT console.]]

1. Within the **Publish** section, fill in the following:

1. For **Specify a topic**, give your channel as `project_name/deployment_name/CloudGemWebCommunicator` (for example, `cgs624803/dep/CloudGemWebCommunicator`).

1. For **Message**, supply a message in the following form:

```
   {
   "Channel":"CloudGemWebCommunicator",
   "Message":"This is a test"
   }
   ```

1. Choose **Publish to topic**.

1. Head back to the CommunicatorSample level to check the outcome. On the same computer, press **Alt+Tab** to return to Lumberyard Editor.

The sample level then displays the message you sent from AWS IoT.
![[Test message received in the CommunicatorSample level that is sent from the AWS IoT console.]]

## Web Communicator Cloud Gem Service API

### Web Communicator Cloud Gem Service API

The general, client, and portal requests below make up the Web Communicator cloud gem service API. These calls are surfaced on the client by the code in `lumberyard_version\dev\Gems\CloudGemWebCommunicator\Code\AWS\ServiceApi\CloudGemWebCommunicatorClientComponent.*` and are consumed by the Cloud Gem Portal. You don't need to invoke them yourself on the client or in the portal.

[GET /service/status](#cloud-canvas-cloud-gem-web-communicator-service-api-get-servicestatus)

[GET /client/channels](#cloud-canvas-cloud-gem-web-communicator-service-api-get-clientchannels)

[POST /client/channel](#cloud-canvas-cloud-gem-web-communicator-service-api-post-clientchannel)

[GET /client/registration/`{registration_type}`](#cloud-canvas-cloud-gem-web-communicator-service-api-get-clientregistrationregistration-type)

[GET /portal/channel](#cloud-canvas-cloud-gem-web-communicator-service-api-get-portalchannel)

[POST /portal/channel](#cloud-canvas-cloud-gem-web-communicator-service-api-post-portalchannel)

[GET /portal/users](#cloud-canvas-cloud-gem-web-communicator-service-api-get-portalusers)

[POST /portal/users](#cloud-canvas-cloud-gem-web-communicator-service-api-post-portalusers)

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

### GET /client/registration/`{registration_type}`

Asks to register a new client. Hands back a `RegistrationResult` object along with a `ChannelRequestResult` object.

**Request Parameters**

| Name | Type | Description |
| --- | --- | --- |
| registration_type | String | The connection type the client uses. Give OPENSSL or WEBSOCKET. |

**RegistrationResult Object**

| Name | Type | Description |
| --- | --- | --- |
| ConnectionType | String | Either OPENSSL or WEBSOCKET. |
| DeviceCert | String | A one-time device certificate, for OpenSSL connections. |
| Endpoint | String | The AWS IoT connection address. |
| EndpointPort | Double | The AWS IoT connection port. |
| PrivateKey | String | A one-time private key, for OpenSSL connections. |
| Result | String | Either DENIED or SUCCESS. |

The `ChannelRequestResult` object holds a `ChannelRequestResultArray` object.

The `ChannelRequestResultArray` object holds a `ChannelInfo` object.

For what the `ChannelInfo` object contains, see [GET /client/channels](#cloud-canvas-cloud-gem-web-communicator-service-api-get-clientchannels).

### Portal Requests

### GET /portal/channel

Lists every requested channel, each with its `CommunicationChannel` or subscription channel.

### POST /portal/channel

Issues a request from the Cloud Gem Portal to broadcast onto a channel. Hands back a response from AWS IoT.

A `BroadcastRequest` object serves as the request parameter.

For what the `BroadcastRequest` object contains, see [POST /client/channel](#cloud-canvas-cloud-gem-web-communicator-service-api-post-clientchannel).

### GET /portal/users

Hands back the list of users to show in the web portal. That list comes inside a `PortalUserListResults` object.

The `PortalUserListResults` object holds a `PortalUserListResultArray`.

The `PortalUserListResultArray` holds a `PortalSetUserStatus` object.

**PortalSetUserStatus Object**

| Name | Type | Description |
| --- | --- | --- |
| ClientID | String | The Amazon Cognito Identity belonging to each user. |
| RegistrationStatus | String | Either REGISTERED or BANNED. |

### POST /portal/users

A request from the portal to change a user's registration status. On success, it adjusts the user's AWS IoT policy to ban or unban them. Hands back a `PortalSetUserStatus` object carrying the user's new status.

A `PortalSetUserStatus` object serves as the request parameter.

For what the `PortalSetUserStatus` object contains, see [GET /portal/users](#cloud-canvas-cloud-gem-web-communicator-service-api-get-portalusers).
