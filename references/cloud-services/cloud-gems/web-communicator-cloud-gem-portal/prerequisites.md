# Web Communicator Cloud Gem Portal

<a id="source-web-communicator-cloud-gem-portal"></a> <a id="source-web-communicator-cloud-gem-portal-1"></a> <a id="source-prerequisites"></a> <a id="source-managing-users"></a> <a id="source-creating-an-openssl-user"></a> <a id="source-changing-the-status-of-a-client"></a> <a id="source-sending-a-message-to-a-specific-client"></a> <a id="source-listening-to-the-messages-sent-to-a-client"></a>

The Web Communicator Cloud Gem Portal is where you administer WebSocket and OpenSSL users, dispatch messages to them, and tune in to messages coming back. OpenSSL users can be created right inside the Cloud Gem Portal, while a WebSocket user is registered from the [CommunicatorSample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md) level. Across the channels reachable over WebSocket connections to the AWS IoT service, the Cloud Gem Portal can both broadcast and receive.

### Prerequisites

What this tutorial takes for granted:
+ Your Lumberyard project has **Cloud Gem Web Communicator** turned on.
+ You've already used Lumberyard's Cloud Canvas Resource Manager to stand up a project stack and a deployment stack in AWS.
+ The Cloud Gem Portal is open (from Lumberyard Editor, choose **AWS**, **Open Cloud Gem Portal**).

If those prerequisites aren't met, walk through [Enabling Gems](../../../gems/enabling-gems.md) to add **Cloud Gem Web Communicator** in the Project Configurator. For information on creating a project stack and a deployment stack, see [Tutorial: Getting Started with Cloud Canvas](../../tutorial-getting-started-with-cloud-canvas/prerequisites.md).

To bring up the Web Communicator cloud gem, click **Web Communicator** within the Cloud Gem Portal's **Cloud Gems** pane.

Illustration: The Web Communicator cloud gem ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

Two tabs make up the Web Communicator cloud gem: a **Users** tab for handling users and a **Channel List** tab for dealing with channels.

### Managing Users

Every one of your clients shows up on the **Users** tab. From there you can create and administer users and fire off individual messages to them.

### Creating an OpenSSL User

**To create an OpenSSL user**

1. From the **Users** tab, click **Create OpenSSL User**. The client IDs and GUIDs in the images below have been shortened for privacy.
Illustration: Create an OpenSSL user in the Web Communicator Cloud Gem Portal ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

A prompt asks you to download these three credentials files, which are generated automatically:
   + `webcommunicatorkey.pem`
   + `webcommunicatordevice.pem`
   + `deviceInfo.json`

1. Put those files in the user storage directory `@user@\certs\aws` belonging to your application or platform. On a PC, that directory is `lumberyard_version\dev\Cache\project_name\pc\user\certs\aws`.

After those credential files are generated, the list gains a new OpenSSL user, like the one in the image below.
Illustration: OpenSSL user created in the Web Communicator Cloud Gem Portal ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

### Changing the Status of a Client

**To change the status of a client**

1. Click the **Client ID** you'd like to change.

1. Open the client's drop-down menu and choose **Ban** to ban the user.
Illustration: Choose Ban to ban a user in the Web Communicator Cloud Gem Portal ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

1. To lift a ban, choose **Unban** for a banned user.
Illustration: Choose Unban to unban a user in Web Communicator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

### Sending a Message to a Specific Client

**To send a message to a specific client**

1. From the drop-down menu of the client you want to reach, choose **Send Message**.
Illustration: Send a message to a user from the Web Communicator Cloud Gem Portal ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

1. Under **Channel**, pick a cloud gem to send the message on.
Illustration: Choose a cloud gem for Channel in the Web Communicator Cloud Gem Portal ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).

1. Type your message into the **Message** box and click **Send Message**.

### Listening to the Messages Sent to a Client

**To listen to the messages sent to a client**

1. Click the ID of the client whose messages you want to monitor.

1. From that client's drop-down menu, choose **Listen**.
Illustration: Choose Listen to monitor the messages from a client ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-cgp.md)).
