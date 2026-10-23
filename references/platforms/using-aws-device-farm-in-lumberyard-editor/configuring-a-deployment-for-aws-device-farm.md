# Using AWS Device Farm in Lumberyard Editor: Configuring a Deployment for AWS Device Farm, Building and Deploying an App to AWS Device Farm

<a id="source-configuring-a-deployment-for-aws-device-farm"></a> <a id="source-building-and-deploying-an-app-to-aws-device-farm"></a>

With a valid AWS profile picked in Lumberyard Editor, the [Deployment Tool] lets you set up a deployment aimed at AWS Device Farm.

**To configure a deployment for AWS Device Farm.**

1. Confirm a valid AWS profile is selected.

1. From Lumberyard Editor, choose **File**, **Project Settings**, **Deploy to device**.

1. In **Deployment Tool**, under **Deploy**, click the **AWS Device Farm** tab.
Illustration: AWS Device Farm features in the Deployment Tool. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).

1. The options listed below pertain specifically to Device Farm.

   | Option | Description |
   | --- | --- |
   | **Load current level** | Unsupported, because the Deployment Tool cannot reach the physical devices Device Farm uses. Name the level to test in your project's `autoexec.cfg` file with a `map levelName` command instead. |
   | **Shader compiler IP address** | The IP address of the shader compiler on your EC2 instance; see Running the Shader Compiler on Amazon EC2. |
   | **Project name** | A Device Farm project; **Add** creates one. |
   | **Device pool name** | A device pool; **Add** creates one, as the next step describes. |
   | **Execution timeout** | Longest test run, in minutes, from 5 to 150. |
   | **Test type** | **Built-in fuzz** is the only choice: it sets the event throttle to 1000, so the test pauses one second between random input events, with an event count of 600. |

1. Adding a device pool brings up the **Device Farm Device Pool** dialog box, which pulls the current list of supported devices from Device Farm.
Illustration: Configuring a Device Farm device pool. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).

1. For **Name**, type a name for your device pool, then pick the devices you want your application tested against.

1. Click **Save**.

### Building and Deploying an App to AWS Device Farm

You are now set to build your app and push it to Device Farm.

**To build and deploy an app to AWS Device Farm**

1. Click **Deploy to Device Farm**. The deployment moves through these stages:

1. Process all assets. The first time assets are processed for the target platform, this can run for a while.

1. Run the WAF build command using `--deploy-android=False` `--android-asset-mode=apk_files`.

1. Run the WAF package command using *--deploy-android=False --android-asset-mode=apk_files*.

1. Upload the app that is created to Device Farm.

1. Schedule the test run on Device Farm.

1. With a test run scheduled, watch its progress in the Deployment Tool's **Device Farm Log** section. Device Farm data updates every 10 seconds.
Illustration: Using the Device Farm Log in the Deployment Tool. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-deployment-tool-device-farm-integration.md)).
**Note**
On some devices the Device Farm test fails when the device is too slow to respond to input. Should that happen, add `r_ShadersAsyncCompiling=1` to your `system_android_es3.cfg` file so shader loads block the main UI thread and it keeps responding.

1. Right-click a run and choose **View details in AWS console** to open that test run in the Device Farm console.

1. Right-click a run and choose **Delete** to remove a test run.


Prerequisites: [owning Using AWS Device Farm in Lumberyard Editor context](prerequisites.md).
