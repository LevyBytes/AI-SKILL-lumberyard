# Testing the Web Communicator Cloud Gem

<a id="source-testing-the-web-communicator-cloud-gem"></a> <a id="source-testing-the-web-communicator-cloud-gem-1"></a> <a id="source-prerequisites-1"></a> <a id="source-test-workflow-summary"></a> <a id="source-test-workflow-steps"></a> <a id="source-a-using-playeraccountsample-to-create-a-player-account"></a> <a id="source-b-using-communicatorsample-to-register-and-connect-a-websocket"></a>

For a quick test of the Web Communicator cloud gem, reach for the CommunicatorSample level that ships with Lumberyard.

### Prerequisites

What this tutorial takes for granted:
+ Your Lumberyard project has both the Web Communicator and Player Account cloud gems turned on (in the [Project Configurator], choose **Cloud Gem Web Communicator** and **Cloud Gem Player Account**).
+ You used the [Cloud Canvas Resource Manager] or the [lmbr_aws command line tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md) to create the following:
  + A [*project stack*](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md) for your project.
  + A [*deployment*](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md) for your project that takes in the **CloudGemWebCommunicator** and **CloudGemPlayerAccount** resource groups.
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
Illustration: The CommunicatorSample level ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

1. Click **Register WebSocket**.
Illustration: Registering a WebSocket ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

The status switches to **Registered**.
Illustration: Registered WebSocket ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

1. Click **Connect WebSocket**.
Illustration: Connecting a WebSocket ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

The status switches to **Connected**.
Illustration: Connected WebSocket ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

1. Click **Request List**.
Illustration: Request channel list ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

Your test channels then appear in the sample level's user interface.
Illustration: The list of communication channels ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

1. Keep the CommunicatorSample level running.

With a WebSocket now registered and connected, you're set to test it.
