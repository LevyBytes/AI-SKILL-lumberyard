# In\-App Purchases Sample

<a id="source-in-app-purchases-sample-multiplayer-sample-adding-variable-references-in-script-canvas-nodes-programmer-guide-"></a> <a id="source-overview"></a> <a id="source-in-app-purchases-sample"></a> <a id="source-in-app-purchases-sample-1"></a> <a id="source-prerequisites"></a> <a id="source-testing-the-in-app-purchases-sample-on-android"></a>

How to put the In-App Purchases (IAP) Gem to work in a Lumberyard application running on a mobile device is what the In-App Purchases sample shows you. For the gem itself, see [In-App Purchases Gem](../../gameplay/in-app-purchases-gem/handling-requests-for-queries-and-purchases.md).

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Testing the In-App Purchases Sample on Android](prerequisites.md)
+ [Testing the In-App Purchases Sample on iOS](testing-the-in-app-purchases-sample-on-i-os.md)

### Prerequisites

Before you can use the In-App Purchases sample, you'll need each of the following:
+ Familiarity with building a Lumberyard application and pushing it to a mobile device. See [Developing for Android and iOS with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-support-intro.md) for more.
+ An iTunes Connect account so you can set the sample up correctly for an iOS device.
+ A Google Play Developer Console account so you can set the sample up correctly for an Android device.

Loading the In-App Purchases sample means editing the `autoexec.cfg` file (found in the `\dev\SamplesProject` directory) so that it carries this line: `map Gems_InAppPurchases_Sample`

You also have to bring the product IDs in the `product_ids.json` file in line with the product IDs over in iTunes Connect or the Google Play Developer Console. That file sits in the `\dev\SamplesProject\IAP_ProductIds` directory.

### Testing the In-App Purchases Sample on Android

An Android device lets you try out the In-App Purchase samples.

**To test the In-App Purchases sample on an Android device**

1. From a command line window, build the SamplesProject application.

1. Head to the [Google Play Developer Console].

1. From the left pane, click **All Applications**.

1. Over in the right pane, click **Create Application**.

1. Walk through the steps to set up a new application. Its package name has to line up with the package name listed under `android_settings` in the `project.json` file, which you'll find in the `\dev\SamplesProject` directory.

1. After the application is created, it shows up on the **All Applications** tab in the Google Play Developer Console. Click it, then in the left pane go to **In-app Products**.

1. From the **In-app Products** page, click **Add new product** to register products buyable through the application.

1. In the left pane of the application page, click **APK** to upload the APK you compiled back in step 1.

1. Set up a closed beta test and register test accounts for it.

1. Push the application onto your device. The in-app products you set up in the Google Play Developer Console show up once you pick **Available Products** inside the application.

At this point you can buy products, view what you've purchased, and consume purchased products within the application.
