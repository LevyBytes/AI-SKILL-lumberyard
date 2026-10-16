# Testing the Web Communicator Cloud Gem: C. Using the AWS IoT Management Console to Publish a Test Message

<a id="source-c-using-the-aws-iot-management-console-to-publish-a-test-message"></a>

In this part, you fire a test from the AWS IoT console's message tool into the CommunicatorSample level.

**To send a test message to the CommunicatorSample level**

1. Take either of these actions:
   + Press **Alt+Tab** to switch over to your browser.
   + Open a browser on a second computer that has internet access.

1. From your browser, sign in to the [AWS Management Console] using the AWS credentials you used to build your project stack and deployment.

1. Choose **Services**, **Internet of Things**, **IoT Core** to bring up the [AWS IoT] console.

1. In the AWS IoT console's left navigation pane, choose **Test**.
Illustration: Choose Test in the AWS IoT console. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

1. Scroll down to the **Publish** section at the bottom of the page.
Illustration: Publishing a test message in the AWS IoT console. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).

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
Illustration: Test message received in the CommunicatorSample level that is sent from the AWS IoT console. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-web-communicator-sample-level.md)).


Prerequisites: [owning command, object or section context](prerequisites.md).
