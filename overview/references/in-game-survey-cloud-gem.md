# In Game Survey Cloud Gem, Leaderboard Cloud Gem, Message Of The Day Cloud Gem, Player Account Cloud Gem Portal ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: In\-Game Survey Cloud Gem; Leaderboard Cloud Gem; Message Of The Day Cloud Gem; Player Account Cloud Gem Portal; Integrating the Player Account Cloud Gem into an Existing Project; Storing Data Associated with a Player Account; Testing the Player Account Cloud Gem; Cloud Gems; Speech Recognition Cloud Gem.

## In\-Game Survey Cloud Gem

### In-Game Survey Cloud Gem

****

| --- |
|  This cloud Gem has been deprecated and is no longer supported. Part of its functionality is broken because it relied on the Cloud Gem Portal, which Lumberyard 1.28 removed. You can find documentation for this Gem from earlier Lumberyard releases in the [Documentation Archive].  |

The In-Game Survey Cloud Gem lets you build surveys for your game and try them out in the **InGameSurveySample**. Active surveys become visible to your players, who can then submit their responses.

## Leaderboard Cloud Gem

### Leaderboard Cloud Gem

****

| --- |
|  This cloud Gem has been deprecated and is no longer supported. Part of its functionality is broken because it relied on the Cloud Gem Portal, which Lumberyard 1.28 removed. You can find documentation for this Gem from earlier Lumberyard releases in the [Documentation Archive].  |

With the Leaderboard cloud gem you can build, review, and tailor leaderboards, including deleting scores, banning players, and lifting bans.

## Message Of The Day Cloud Gem

### Message Of The Day Cloud Gem

****

| --- |
|  This cloud Gem has been deprecated and is no longer supported. Part of its functionality is broken because it relied on the Cloud Gem Portal, which Lumberyard 1.28 removed. You can find documentation for this Gem from earlier Lumberyard releases in the [Documentation Archive].  |

The Message of the Day Cloud Gem lets you line up messages for your game to pull in.

## Player Account Cloud Gem Portal

### Player Account Cloud Gem Portal

A self-contained player authentication and management solution built on Amazon Cognito is what the Player Account Cloud Gem delivers. Bundled in are a player registration API, two-step verification out of the box, and handling for both anonymous and authenticated players. Through your Cloud Gem Portal you can administer players and hand-register, delete, ban, and update their accounts.

### Prerequisites

The following are assumed by this tutorial:
+ You're working in a Lumberyard project with **Cloud Gem Player Account** turned on.
+ A project stack of yours already exists in [Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md).
+ A deployment stack carrying Player Account Cloud Gem resources is in place in Cloud Canvas Resource Manager.
+ The Cloud Gem Portal is open (within Lumberyard Editor, choose **AWS**, **Cloud Gem Portal**.)

Should you fall short of the prerequisites, work through [Enabling Gems](gems-system-using-project-configurator.md) to bring in **Cloud Gem Player Account** via the Project Configurator. To learn how to build a project stack and a deployment stack, see [Tutorial: Getting Started with Cloud Canvas](cloud-canvas-tutorial.md).

### Legal Restrictions

It falls to you to (a) give your end users legally sufficient privacy notices; (b) secure whatever consent is needed from the end user before you collect, use, transfer, or store any end user's name, password, other login credentials, or any of their personal data or personally identifiable information that you (or any third-party plug-in or service provider you depend on) can reach; (c) use, and let others reach and use, the information solely for the purposes the end user has allowed; and (d) see that the information gets collected, used, transferred, and stored in line with every law, rule, and regulation that applies in the jurisdictions where your applications run.

### Using the Player Account Cloud Gem Portal

To launch the Player Account Cloud Gem Portal, choose **Player Account** on the **Cloud Gems** page.

### Adding Players

Up first is the **Player Account** page, listing every player account in your game. When your game has no players yet, that list shows nothing.

**To add a player to your game**

1. To add a player, choose **Add Account**.

1. Within the **Add Account** dialog box, supply the relevant details. The only mandatory fields are **Username** and **Email**.

Once you've supplied the details, the player shows up in the list of player accounts.

Every player entry carries these fields:
   + **User Name** – The user name held in Amazon Cognito.
   + **Player Name** – Within the game, the player's name.
   + **Cognito Identity ID** – The player's unique ID in the Amazon Cognito database. This field starts out empty and gets populated after the player first signs in.
   + **Email** – The player's email.
   + **Account ID** – An ID assigned automatically.
   + **Account Status** – The account's present state. These statuses can appear:
     + **Archived** – Inactivity caused the account to be archived. You can adjust this from the Amazon Cognito console.
     + **Compromised** – This account calls for more investigation from the Amazon Cognito console.
     + **Disabled** – Right now this player account sits disabled. Re-enabling it is done through the Amazon Cognito console.
     + **Force Change Password** – Because an AWS administrator set up the player account via Amazon Cognito, the player must replace their temporary password before they can sign in successfully.
     + **Reset Required** – The player's account got imported, but the player hasn't logged in yet.
     + **Unconfirmed** – The player account hasn't confirmed its email address or phone number. Until confirmation happens, the account can't be used. To confirm one by hand, see [Confirming an Account](#cloud-canvas-cloud-gem-player-account-confirming-an-account) later in this document.
     + **Unknown** – The account sits in an unknown state. Turn to the Amazon Cognito console to dig deeper.

1. The box and filter at the **Player Account** page's upper right let you search through the list of player accounts.

### Viewing and Editing Account Details

To see an account's details, click that account. Extra account details appear on the **Player Account Profile** page.

To change the player's information, click the settings  icon within the **Player Account Profile** box.

Every field can be edited apart from **Account ID** and **Username**.

### Confirming an Account

The Player Account Cloud Gem Portal lets you confirm any account whose status reads **Unconfirmed**.

**To confirm an account**

1. Select the player account carrying **Unconfirmed** status.

1. Beside the settings icon, click the arrow.

1. Choose **Confirm Account**.

### Banning an Account

Once banned, an account is locked out of logging in to the game.

**To ban an account**

1. On the **Player Account** page, locate the player and click their ban  icon.

1. When the **Ban Player Account** confirmation dialog box appears, choose **Save**. That player drops off the **Accounts** tab.

1. Switch to the **Banned Players** tab, where the just-banned account now appears in the banned players list.

### Removing a Ban

Lifting a ban from an account resembles applying one.

**To remove an ban from an account**

1. On the **Player Account** page, switch to the **Banned Players** tab.

1. For the account you mean to reinstate, click its ban  icon.

1. When the confirmation dialog box appears, choose **Save**.

1. Switch back to the **Accounts** tab, where the account once again appears among the players.

### Next Steps

With player accounts added to your Cloud Gem Portal, you can begin putting them to work in your game. The Lumberyard team always welcomes feedback on cloud gems and ideas for making them better. Don't hesitate to get in touch on our [forums] or email lumberyard-feedback@amazon.com

## Integrating the Player Account Cloud Gem into an Existing Project

### Integrating the Player Account Cloud Gem into an Existing Project

Bringing the Player Account Cloud Gem into a project that already exists comes down to three things: turning the gem on, refreshing your deployment stack, and wiring the gem into the menu your game already presents.

**To integrate the Player Account Cloud Gem into an existing project**

1. Turn the gem on. Open the Project Configurator and click **Cloud Gem Player Account**.

1. [Create or update the project stack](cloud-canvas-ui-rm-project-stack.md).

An Amazon Cognito user pool backs the Player Account Cloud Gem. Projects originally created on a Lumberyard release older than 1.9 need an update: open a command prompt in the \dev directory and run the command below.

```
   lmbr_aws project update
   ```

1. [Create or update the deployment stack](cloud-canvas-ui-rm-deployments.md). Confirm that the `CloudGemPlayerAccount` resource group is part of your deployment. Should that resource group be absent, verify first that the Cloud Gem Player Account gem is switched on in the Project Configurator.

1. From a command prompt, run the command below to refresh the deployment access stack.

```
   lmbr_aws deployment update-access
   ```

Running this links the `CloudGemPlayerAccount` resource group properly to the `PlayerAccess` identity pool inside the deployment access stack.

1. Wire the gem into your game menu. The features we suggest including are:

   + **A global signout** – Players gain a security control here that invalidates every token tied to an account across all devices, useful when a device goes missing or is taken. The sample level demonstrates exposing this on its own. When a leaked previous password has already produced authentication tokens, the menu can be set to globally sign out on its own right after a password change. Implement it this way:

1. Watch for the `CloudGemPlayerAccountNotifications::OnChangePasswordComplete` EBus event.

1. On confirmation that the password change went through, dispatch the event below.

```
        EBUS_EVENT(CloudGemPlayerAccountRequestBus, GlobalSignOut, username)
        ```

+ **Email verification** – Adding an email verification stage means a forgotten password can still be recovered through email to regain account access. The wording of those verification emails is customizable through Lambda triggers. Adding a fresh Lambda trigger to the AWS CloudFormation template is done through the `LambdaConfig` property of `PlayerUserPool`, found in the `dev\Gems\CloudGemPlayerAccount\AWS\resource-template.json` file. For more information, see [Customizing User Pool Workflows by Using AWS Lambda Triggers].

## Storing Data Associated with a Player Account

### Storing Data Associated with a Player Account

Every player account is assigned a random account ID. Whenever you persist data tied to a player, rely on that ID rather than the identifiers handed out by the Amazon Cognito user and identity pools. The reasons to do so are these:
+ The `PlayerAccounts` table, defined in `dev\Gems\CloudGemPlayerAccount\AWS\resource-template.json`, is what Lumberyard uses to map account IDs onto Amazon Cognito IDs. Keying a player's data to the account ID lets you migrate all of that player's data from one identity to another just by editing the mapping.

+ There's no guarantee a given player keeps the same Amazon Cognito ID on the Amazon Cognito identity pool. A merge of identities, for instance, can change it. Because Amazon Cognito identity pools face the public, nothing stops identities from being merged.

+ Should you set up the `PlayerAccess` identity pool to accept identity providers beyond the Amazon Cognito user pool, the user pool's user name won't apply to players who signed in through a different provider.

+ A user name removed from the Amazon Cognito user pool can be claimed again later. Amazon Cognito user pools are publicly visible, and they place no barrier against a player deleting his or her own user name.

The `PlayerAccounts` table includes a `PlayerName` field to illustrate one way of storing player data on an account. While the Amazon Cognito user pool can hold a range of attributes and could serve to store player data too, that approach is discouraged once you set the `PlayerAccess` identity pool to draw on more than a single identity provider. Under that setup, certain players may have no user in the Amazon Cognito user pool at all.

**Warning**
Never persist data, directly or indirectly, on the server for unauthenticated (guest or anonymous) players identified by an Amazon Cognito ID. Here is why you should avoid storing it:
Anyone who learns the Amazon Cognito ID of an unauthenticated account can seize that identity by attaching it to a user under their own control. Once a device is lost or an identity is taken, its first owner has no path back to the account. For more information on identity pools, see [Identity Pools].

Each time the player signs in and out, the locally stored unauthenticated Amazon Cognito ID is replaced with a fresh one.

Once that local overwrite happens, the player cannot retrieve the old unauthenticated Amazon Cognito ID. While the identity lingers in the identity pool, both it and the data tied to its Amazon Cognito ID are effectively orphaned.

A growing pile of orphaned identities can throw off any attempt to count how many players you actually have.

When a player who used an unauthenticated identity later opens a fresh account, the account ID from that unauthenticated identity is not carried forward into the new one.

### Obtaining Player Account IDs

The techniques below let you fetch player account IDs and account details programmatically.
+ **To get a player's account ID in game** – Invoke `GetPlayerAccount` on the `CloudGemPlayerAccountRequestBus`. That EBus is declared in `dev\Gems\CloudGemPlayerAccount\Code\Include\CloudGemPlayerAccount\CloudGemPlayerAccountBus.h`. You'll find the player's account ID inside the `AccountResultInfo` parameter of `CloudGemPlayerAccountNotificationBusHandler::OnGetPlayerAccountComplete`.

+ **To get the account ID from a Lambda function located behind an API Gateway** – Since Amazon API Gateway hands the Amazon Cognito ID to the Lambda function, that function is able to resolve the account ID. For a fast lookup, turn to the global secondary index `CognitoIdentityIdIndex` on the `PlayerAccounts` table. That `PlayerAccounts` table is defined in `dev\Gems\CloudGemPlayerAccount\AWS\resource-template.json`.

+ **To get the caller's account information without relying on the caller to provide its account ID** – Lean on the request's authentication parameters. The code in `dev\Gems\CloudGemPlayerAccount\AWS\lambda-function-code\api\account.py` shows an example.

## Testing the Player Account Cloud Gem

### Testing the Player Account Cloud Gem

For trying out the Player Account Cloud Gem, the CloudGemSamples project shipped with Lumberyard works well.

**To test the Player Account Cloud Gem**

1. Within the Project Configurator, pick the **CloudGemSamples** project.

1. Launch Lumberyard Editor.

1. From the **Welcome to Lumberyard Editor** screen, choose **Open level**, **Levels**, **PlayerAccountSample**, **Open**.

1. Choose **AWS**, **Cloud Canvas**, **Select a Deployment**.

1. Pick the deployment you intend to use, then click **OK**.

1. Hit **Ctrl+G** to launch the game.

1. From the sample's main menu, click **Create Account**.
![[Create account]]
**Note**
Should **Create Account** not be visible, click **Sign Out** and have another go.

1. Provide a user name, a password, and an email account you can reach.
![[Type test credentials]]

1. Click **Create**.

1. Grab the confirmation code that arrives in that email account.

1. Back in Lumberyard, drop the confirmation code into the **Verification Code** box and click **Verify**.
![[Verification code]]

1. Sign in with the password you set a moment ago. Doing so exercises the custom authentication flow.
![[Sign in]]

1. Click **Manage Account**.
![[Manage account]]

1. Click **Edit Account**.
![[Edit account]]

1. Enter a value for **Player Name**, then click **Save**. This exercises the player service API.
![[Type a player name]]

The main menu now shows the player name you entered.
![[Player name in main menu]]

1. Press **ESC** to halt the game.

1. Within Lumberyard Editor, choose **AWS**, **Open Cloud Gem Portal**.

1. In the Cloud Gem Portal, select the deployment you're testing against.
![[Choose deployment]]

1. Click **Player Account**.
![[Click Player Account]]

1. The account you just made appears in the gem.
![[Click the account]]

Select that account to open its details for editing. These actions exercise the administrative service API.

1. From **Player Account Profile**, click the gear ![[Image NOT FOUND]] icon to edit the player's profile.
![[Click Edit]]

1. Alter the player name, then click **Save**.
![[Change the player name]]

1. Confirm the edit in that player's profile.
![[Verify change]]

## Cloud Gems

### Cloud Gems

****

| --- |
|  Certain cloud Gems have been deprecated and are no longer supported.  |

Think of a cloud gem as a self-contained bundle that packages one slice of cloud-connected behavior together with its assets and AWS resource definitions. Everything you need to bolt cloud-connected functionality onto your project ships inside the gem.

The cloud gems below come with Lumberyard. Switch them on for a project from the [Lumberyard Project Configurator](configurator-intro.md) tool.
+ [Compute Farm](cloud-canvas-cloud-gem-compute-farm.md) **(deprecated)** – Splits large-scale jobs apart for processing across a fleet of Amazon EC2 instances.
+ [Defect Reporter](cloud-canvas-cloud-gem-defect-reporter-intro.md) **(deprecated)** – Makes gathering and managing defect-report data from users simpler and more customizable.
+ [Dynamic Content](cloud-canvas-cloud-gem-dc-manager.md) – Lets Lumberyard `.pak` files holding new or updated game assets be pushed to the cloud, from which the game client later downloads them automatically.
+ [Game Metrics](cloud-canvas-metrics-gem.md) **(deprecated)** – Gathers event data about player behavior for later analysis or to fire off event-driven actions.
+  [In-Game Survey](cloud-canvas-cloud-gem-in-game-survey.md) **(deprecated)** – Build surveys for your game, try them out, and publish them.
+ [Leaderboard](cloud-canvas-cloud-gem-leaderboard.md) **(deprecated)** – Keeps a player's high scores and serves leaderboards that rank players.
+ [Message Of The Day](cloud-canvas-cloud-gem-message-of-the-day.md) **(deprecated)** – Times the delivery of messages to game clients, such as new product announcements or holiday greetings.
+ [Player Account](cloud-canvas-cloud-gem-player-account.md) – Delivers a self-contained player authentication and management solution built on Amazon Cognito.
+  [Speech Recognition](cloud-canvas-cloud-gem-speech-recognition-intro.md) **(deprecated)** – Bring speech recognition and natural language processing into your Lumberyard game. Behind it sits the [Amazon Lex] service, which recognizes and interprets spoken input.
+ [](cloud-canvas-cloud-gem-text-to-speech-intro.md) **(deprecated)** – Bring synthesized speech to your gameplay and workflows. The Cloud Canvas Text-to-Speech (TTS) Cloud Gem is powered by [Amazon Polly], a text-to-speech service that converts text into lifelike speech.
+  [Web Communicator](cloud-canvas-cloud-gem-web-communicator.md) – Push AWS cloud service events out to the editors or clients connected to your game. Those editors or game clients can act on the information to refresh themselves without polling AWS for changes.

**Topics**
+ [Using the AWS Script Behaviors Cloud Gem](cloud-canvas-cloud-gem-aws-script-behavior-intro.md)
+ [Compute Farm Cloud Gem](cloud-canvas-cloud-gem-compute-farm.md)
+ [Defect Reporter Cloud Gem](cloud-canvas-cloud-gem-defect-reporter-intro.md)
+ [Using Dynamic Content Manager](cloud-canvas-cloud-gem-dc-manager.md)
+ [Game Metrics Cloud Gem](cloud-canvas-metrics-gem.md)
+ [In-Game Survey Cloud Gem](cloud-canvas-cloud-gem-in-game-survey.md)
+ [Leaderboard Cloud Gem](cloud-canvas-cloud-gem-leaderboard.md)
+ [Message Of The Day Cloud Gem](cloud-canvas-cloud-gem-message-of-the-day.md)
+ [Player Account Cloud Gem Portal](cloud-canvas-cloud-gem-player-account.md)
+ [Speech Recognition Cloud Gem](cloud-canvas-cloud-gem-speech-recognition-intro.md)
+ [Text to Speech Cloud Gem (Using Amazon Polly)](cloud-canvas-cloud-gem-text-to-speech-intro.md)
+ [Web Communicator Cloud Gem](cloud-canvas-cloud-gem-web-communicator.md)

## Speech Recognition Cloud Gem

### Speech Recognition Cloud Gem

****

| --- |
|  This cloud Gem is deprecated and no longer supported. Part of its functionality is broken because it relies on the Cloud Gem Portal, which Lumberyard 1.28 removed. Documentation for this Gem from earlier Lumberyard releases lives in the [Documentation Archive].  |

The Speech Recognition Cloud Gem lets you add speech recognition and natural language processing to a Lumberyard game. It draws on the [Amazon Lex service], which reads the intent behind a player's spoken input so your game can respond appropriately. Players are free to speak naturally and never have to memorize or recite set phrases to trigger commands.
