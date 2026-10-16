# Testing the Player Account Cloud Gem: Testing the Player Account Cloud Gem

<a id="source-testing-the-player-account-cloud-gem"></a> <a id="source-testing-the-player-account-cloud-gem-1"></a>

For trying out the Player Account Cloud Gem, the CloudGemSamples project shipped with Lumberyard works well.

**To test the Player Account Cloud Gem**

1. Within the Project Configurator, pick the **CloudGemSamples** project.

1. Launch Lumberyard Editor.

1. From the **Welcome to Lumberyard Editor** screen, choose **Open level**, **Levels**, **PlayerAccountSample**, **Open**.

1. Choose **AWS**, **Cloud Canvas**, **Select a Deployment**.

1. Pick the deployment you intend to use, then click **OK**.

1. Hit **Ctrl+G** to launch the game.

1. From the sample's main menu, click **Create Account**.
Illustration: Create account ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).
**Note**
Should **Create Account** not be visible, click **Sign Out** and have another go.

1. Provide a user name, a password, and an email account you can reach.
Illustration: Type test credentials ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Click **Create**.

1. Grab the confirmation code that arrives in that email account.

1. Back in Lumberyard, drop the confirmation code into the **Verification Code** box and click **Verify**.
Illustration: Verification code ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Sign in with the password you set a moment ago. Doing so exercises the custom authentication flow.
Illustration: Sign in ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Click **Manage Account**.
Illustration: Manage account ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Click **Edit Account**.
Illustration: Edit account ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Enter a value for **Player Name**, then click **Save**. This exercises the player service API.
Illustration: Type a player name ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

The main menu now shows the player name you entered.
Illustration: Player name in main menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Press **ESC** to halt the game.

1. Within Lumberyard Editor, choose **AWS**, **Open Cloud Gem Portal**.

1. In the Cloud Gem Portal, select the deployment you're testing against.
Illustration: Choose deployment ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Click **Player Account**.
Illustration: Click Player Account ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. The account you just made appears in the gem.
Illustration: Click the account ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

Select that account to open its details for editing. These actions exercise the administrative service API.

1. From **Player Account Profile**, click the gear [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md) icon to edit the player's profile.
Illustration: Click Edit ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Alter the player name, then click **Save**.
Illustration: Change the player name ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).

1. Confirm the edit in that player's profile.
Illustration: Verify change ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account-testing.md)).
