# Player Account Cloud Gem Portal

<a id="source-player-account-cloud-gem-portal"></a> <a id="source-player-account-cloud-gem-portal-1"></a> <a id="source-prerequisites"></a> <a id="source-legal-restrictions"></a> <a id="source-using-the-player-account-cloud-gem-portal"></a> <a id="source-adding-players"></a> <a id="source-viewing-and-editing-account-details"></a> <a id="source-confirming-an-account"></a>

A self-contained player authentication and management solution built on Amazon Cognito is what the Player Account Cloud Gem delivers. Bundled in are a player registration API, two-step verification out of the box, and handling for both anonymous and authenticated players. Through your Cloud Gem Portal you can administer players and hand-register, delete, ban, and update their accounts.

### Prerequisites

The following are assumed by this tutorial:
+ You're working in a Lumberyard project with **Cloud Gem Player Account** turned on.
+ A project stack of yours already exists in [Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md).
+ A deployment stack carrying Player Account Cloud Gem resources is in place in Cloud Canvas Resource Manager.
+ The Cloud Gem Portal is open (within Lumberyard Editor, choose **AWS**, **Cloud Gem Portal**.)

Should you fall short of the prerequisites, work through [Enabling Gems](../../../gems/enabling-gems.md) to bring in **Cloud Gem Player Account** via the Project Configurator. To learn how to build a project stack and a deployment stack, see [Tutorial: Getting Started with Cloud Canvas](../../tutorial-getting-started-with-cloud-canvas/prerequisites.md).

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
     + **Unconfirmed** – The player account hasn't confirmed its email address or phone number. Until confirmation happens, the account can't be used. To confirm one by hand, see [Confirming an Account](prerequisites.md) later in this document.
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
