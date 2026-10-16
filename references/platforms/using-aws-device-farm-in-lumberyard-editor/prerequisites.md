# Using AWS Device Farm in Lumberyard Editor

<a id="source-using-aws-device-farm-in-lumberyard-editor-lumberyard-performance-tuning-guidelines-for-mobile-devices"></a> <a id="source-overview"></a> <a id="source-using-aws-device-farm-in-lumberyard-editor"></a> <a id="source-using-aws-device-farm-in-lumberyard-editor-1"></a> <a id="source-prerequisites"></a> <a id="source-creating-an-aws-profile-in-lumberyard-editor"></a> <a id="source-accessing-the-device-farm-console-from-lumberyard-editor"></a>

With [AWS Device Farm ] you can run your Android or iOS apps across a wide range of device types without owning any of the hardware. It helps surface and fix compatibility problems across many devices at once. The [Device Farm Developer Guide] covers Device Farm in more depth.

As of Lumberyard 1.20, the Lumberyard Editor [Deployment Tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-build-deploy.md) lets you set Device Farm as one of your deployment targets.

Illustration: Lumberyardintegration with AWS Device Farm. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).

### Prerequisites

Before using Device Farm from Lumberyard Editor, make sure you meet these requirements:
+ The Cloud Gem Framework gem, enabled for your project in the Project Configurator.
Illustration: The Cloud Gem Framework gem in Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).

To learn how the Project Configurator enables gems, consult [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).
+ A set of Amazon Web Services (AWS) credentials and access keys.
  + Lacking an AWS account, walk through the steps below to set one up.

**To sign up for an AWS account**

1. Open the AWS account sign-up page.

1. Follow the online instructions.

A portion of registration asks you to take a phone call and key a verification code into the phone's keypad.
  + Details on access keys live at [How do I create an AWS access key?].
  + The [AWS Free Tier] page explains the AWS Free Tier.
+ Device Farm expects a shader compiler to be running on an Amazon Elastic Compute Cloud (Amazon EC2) instance. See [Running the Shader Compiler on Amazon EC2](../running-the-shader-compiler-on-amazon-ec2/prerequisites.md) for the details.

### Creating an AWS Profile in Lumberyard Editor

Once you hold a set of AWS credentials, turn them into a Lumberyard Editor profile.

**To enter your credentials in Lumberyard Editor**

1. From Lumberyard Editor, choose **AWS**, **Credentials manager**.
Illustration: Open Credentials manager ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).

1. Within the **Credentials Manager** dialog box, click **Add profile**.
Illustration: Click Add profile ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).

1. In the **Add profile** dialog box, fill in the requested fields.
Illustration: Enter profile information for your AWS account in Lumberyard Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).
   + For **Profile name**, type a name for the profile.
   + For **AWS access key** and **AWS secret key**, type the access key and secret key.

**Important**

Keep these credentials private and never commit them to source control. They give control of your AWS account, and a bad actor could rack up charges.

1. Click **Save**.

1. In **Credentials Manager**, click **OK**.

A profile tied to your credentials now exists. It is stored locally on your machine inside your AWS credentials file, which typically sits in your C:\Users\`user_name`\.aws\ directory.

### Accessing the Device Farm Console from Lumberyard Editor

With the new profile chosen in the **Credentials Manager**, Lumberyard Editor can open the Device Farm console for you.

**To access the Device Farm console from Lumberyard Editor**

1. Choose **AWS**, **Credentials Manager** and confirm a profile is selected.

1. Choose **AWS**, **Open AWS Console**, **Device Farm**. Doing so logs you into AWS and starts a fresh session.
