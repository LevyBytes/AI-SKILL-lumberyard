# In\-App Purchases Sample: Testing the In-App Purchases Sample on iOS

<a id="source-testing-the-in-app-purchases-sample-on-ios"></a>

An iOS device lets you try out the In-App Purchases sample.

**To test the In-App Purchases sample on an iOS device**

1. Head to [iTunes Connect].

Creating applications requires an admin account.

1. Click **My Apps**.

1. Near the top left of the page, click **+** to start a new application.

The bundle identifier has to match the one set for your product in Xcode. To track it down, open your Lumberyard project (SamplesProject, say) in Xcode. The bundle identifier also lives in the `Info.plist` file (found in the `\Code\SamplesProject\Resources\IOSLauncher` directory).

1. From the **My Apps** page, click the application you just created.

1. In the top pane of the application page, click **Features**.

1. Within the left pane of the **Features** page, click **In-App Purchases**.

1. On the **In-App Purchases** page, click **+** to register products buyable through the application.

1. Once you've finished adding in-app purchase products, return to the iTunes Connect home page.

1. In iTunes Connect, click **Users and Roles**.

1. From the **Users and Roles** page, click **Sandbox Testers**.

1. On the **Sandbox Testers** page, click **+** to register sandbox tester accounts.
**Important**
Never sign in with this account on your device. Doing so deactivates the sandbox testing account, forcing you to make a new one.

1. On your device, go to **Settings**, **iTunes**, and sign out of every account currently logged in.

1. Deploy and launch the application out of Xcode. At the prompt, sign in on the device with your sandbox tester account.

From here you can review available products, buy products, view what you've purchased, and more. Buying a product brings up a note letting you know you're in the sandbox environment and won't actually be charged.


Prerequisites: [owning command, object or section context](prerequisites.md).
