# Integrating the Player Account Cloud Gem into an Existing Project: Integrating the Player Account Cloud Gem into an Existing Project

<a id="source-integrating-the-player-account-cloud-gem-into-an-existing-project"></a> <a id="source-integrating-the-player-account-cloud-gem-into-an-existing-project-1"></a>

Bringing the Player Account Cloud Gem into a project that already exists comes down to three things: turning the gem on, refreshing your deployment stack, and wiring the gem into the menu your game already presents.

**To integrate the Player Account Cloud Gem into an existing project**

1. Turn the gem on. Open the Project Configurator and click **Cloud Gem Player Account**.

1. [Create or update the project stack](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md).

An Amazon Cognito user pool backs the Player Account Cloud Gem. Projects originally created on a Lumberyard release older than 1.9 need an update: open a command prompt in the \dev directory and run the command below.

```
   lmbr_aws project update
```

1. [Create or update the deployment stack](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md). Confirm that the `CloudGemPlayerAccount` resource group is part of your deployment. Should that resource group be absent, verify first that the Cloud Gem Player Account gem is switched on in the Project Configurator.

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
