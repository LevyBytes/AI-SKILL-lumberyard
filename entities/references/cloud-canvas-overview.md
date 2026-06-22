# Cloud Canvas Overview, Resource Mappings, Player Identity, Create Iam Users And Groups To Administer Cloud Canvas Teams

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Cloud Canvas Overview; Resource Mappings; Player Identity; Create IAM Users and Groups to Administer Cloud Canvas Teams.

## Cloud Canvas Overview

### Cloud Canvas Overview

Cloud Canvas is the tool for managing cloud resources and wiring your game into the AWS cloud. Grasping its concepts pays off for everyone on your team who touches the cloud-connected parts of your game, designers, programmers, and testers alike.

What this section walks through:
+ What Cloud Canvas is and how it ties into your AWS account
+ The set of Amazon Web Services that Cloud Canvas backs
+ The way Cloud Canvas eases managing your resources
+ How cloud gems let your game talk to the cloud

### Prerequisites

Come into this topic with a working grasp of the [Lumberyard engine](lumberyard-intro.md).

### AWS, Cloud Canvas, and Lumberyard

Amazon Web Services (AWS) is a broad, capable family of cloud-based services. They let you upload or download files, reach databases, run code in the cloud, and do plenty more. Leaning on a cloud service spares you from maintaining the infrastructure underneath it.

### Cloud-Based Resources

You tap an AWS cloud service through a resource, a cloud-based entity standing ready for your use, help, or support. A database, a place to keep files, the code a service runs, and more all count as resources.

A resource you create lives in the cloud, yet you can use it and govern its contents. You also set which individuals or groups may reach or use it. You might, for instance, let the general public read your database while barring them from writing to or altering it.

### Resource Groups

To build a connected game feature like a high score table, you set up a resource group in Cloud Canvas. That resource group spells out the AWS resources your feature depends on. Each connected game feature, then, takes shape as a resource group in Cloud Canvas.

### AWS Accounts

An AWS account owns your resources. That account is what lets you and your team share access to the same resources. Your team's AWS account might, say, own a database resource so you and a teammate can both operate on the same database.

Someone on your team, perhaps you, serves as an administrator. The administrator sets up the AWS account for the team and grants team members access to the account's resources.

### Lumberyard, Cloud Canvas, and Cloud Gems

Cloud Canvas is a Lumberyard Gem (extension) that lets your Lumberyard games communicate with AWS resources. To fold communication with Amazon Web Services straight into your game logic, lean on [cloud gems](cloud-canvas-cloud-gems-intro.md).

Cloud gems can drive your game's leaderboards and messages of the day, for instance, along with in-game surveys and both speech recognition and text-to-speech.

### Amazon Web Services Supported by Cloud Canvas

Cloud Canvas opens up several AWS offerings that can enrich your game.

### File Storage in the Cloud

To keep files in the cloud, you've got Amazon Simple Storage Service (Amazon S3) backed by Cloud Canvas. Amazon S3 gives you a storage resource called a bucket, which you can picture as a big folder. You can lay out a directory structure inside an Amazon S3 bucket much as you would on a local machine. Amazon S3 buckets serve games in several ways, among them:
+ Holding files your game can download. Those files might be levels, characters, or other extensions for your game. New files can land after your game ships. Because your game uses Cloud Canvas to fetch and fold in this content, your customers don't have to grab a new client.
+ Taking in player-generated content your game uploads. Your game might, for example, snap a screenshot whenever a player downs the final boss. Cloud Canvas pushes the screenshot to your bucket, and your game can surface it on a website or to other players.

### Databases

For cloud storage of data like a person's name, phone number, and address, the Amazon DynamoDB database service is what Cloud Canvas gives you. Amazon DynamoDB works with resources called tables. These tables expand and shift as you build and iterate your game.

Here are a few ways Amazon DynamoDB table resources can serve your game:
+ Follow a player's account details and statistics. Hand each player a unique ID so you can pull up their hit points, inventory, gold, and friends.
+ Add or drop fields to make room for new resource groups in your game.
+ Carry out data analyses. You could, for instance, run involved queries to learn how many players have earned a given achievement.
+ Run game-wide resource groups or events, like querying a high score table or pulling a message of the day.

### Executing Cloud-Based Logic

When you want to run code in the cloud, Cloud Canvas opens up the AWS Lambda service. AWS Lambda runs resources called functions. You hand over the code for a Lambda function, and your game reaches the Lambda service through Cloud Canvas to run it. The Lambda service then passes the function's data back to the game.

Your Lambda functions can even reach out to other Amazon Web Services like Amazon DynamoDB and act on their resources. A few examples follow:
+ **Submit a high score** – A Lambda function can take a player's ID and new score, find the player ID in the database, weigh the score against existing ones, and overwrite the top score where warranted.
+ **Sanitize your data** – A Lambda function can screen for malicious or odd input. Say the top players never clear 1,000 yet someone submits a fresh high score of 999,999,999; your Lambda function can intercept that submission and either turn it away or flag it for review.
+ **Perform server-side authoritative actions** – Cloud Canvas can invoke your Lambda functions to steer in-game economies. When a player moves to buy an item, for instance, your Lambda function can check a database to confirm the player can afford it. The function can then subtract the cost from the player's account and drop the item into the player's inventory.

### Identity and Permissions

To handle a player's identity and gate access to AWS resources in the cloud, lean on the Amazon Cognito service that Cloud Canvas brings in.

Amazon Cognito can mint unique anonymous identities for your players, each bound to a specific device. It can likewise authenticate identities from identity providers such as Login with Amazon, Facebook, or Google. That hands your game a steady player ID able to move smoothly from anonymous play on one device to authenticated play across many. Consider these cases:
+ Players begin your game anonymously and keep their progress on the device. Later, to "upgrade" the experience, you invite them to authenticate through one of the login providers noted. Once a player supplies an authenticated ID, you can park their progress in the cloud, letting them reach it from device to device.
+ You get to dictate which AWS resources players may reach. You might, say, let the "Get the Latest High Scores" Lambda function be invoked by anyone at all, your game and outside websites included. Yet you could restrict the "Submit High Scores" function to your game's players so the high score table stays trustworthy. Cloud Canvas is where you manage permissions like these.

## Resource Mappings

### Resource Mappings

A resource mapping is what ties the friendly names a game declares in its [Resource Definitions](cloud-canvas-resource-definitions.md) to the real names that AWS assigns to the resources built for one or more particular [Resource Deployments](cloud-canvas-resource-deployments.md). To illustrate, a DynamoDB table referred to as `LeaderboardTable` might end up mapped onto something resembling the following:

```
CloudGemSamples-CGSamplesDeployment-CloudGemLeaderboard-78AIXR0N0O4N-LeaderboardTable-1I1ZC6YO7KU7F
```

Reading that sample from left to right: `CloudGemSamples` identifies the project stack, `CGSamplesDeployment` identifies the deployment, and `CloudGemLeaderboard` identifies the resource group. AWS CloudFormation injects the `78AIXR0N0O4N` and `1I1ZC6YO7KU7F` segments so the full name stays unique across time. Because of that, deleting a resource and recreating another one under the same logical name still yields a different physical resource ID.

Teams normally rely on one deployment (and therefore one set of mappings) while building the game and a separate deployment for the shipped version. On top of that, individual development, test, and other teams frequently run their own deployments, giving each team a mapping set of its own.

Which deployment serves as the development default is recorded in the [**project-settings.json**](cloud-canvas-resource-deployments.md#cloud-canvas-project-settings) file. That file lives in the Amazon S3 configuration bucket at `/s3/buckets/<projectname>-configuration-<ID>/project-settings.json`. Any individual user can override it through the `dev\Cache\{project}\pc\user\AWS\`[user-settings.json](cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file. To switch the default deployment, run the `lmbr_aws` [deployment default](cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-default) command or go through the [Cloud Canvas Resource Manager](cloud-canvas-ui-select-deployment.md#cloud-canvas-ui-select-deployment-default).

Whenever you launch the game from the Lumberyard IDE during development by pressing **Ctrl+G**, the mappings in play come from the [user-settings.json](cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file. Lumberyard refreshes that file on its own whenever the default deployment changes, whenever the default deployment is updated, and whenever Lumberyard Editor launches. For a manual refresh, run the `lmbr_aws` [mappings update](cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command.

For a release build started by a game launcher built in Lumberyard, the player-role and server-role mappings instead reside in the `dev\{project}\Config\` directory. You refresh those by hand with the `lmbr_aws` [`mappings update --release`](cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command, which writes a `<deployment_name>.player.awsLogicalMappings.json` file for the player role plus a `<deployment_name>.server.awsLogicalMappings.json` file for the server role. To pick which deployment supplies the release mappings, pass the `--deployment {deployment_name}` argument to the `lmbr_aws mappings update` command.

### The Mappings Component

Starting with Lumberyard 1.11, a Mappings component inside the Cloud Gem Framework Gem carries out the mapping work. That Mappings component (`dev\Gems\CloudGemFramework\vN\Code\Source\MappingsComponent.h`) is a required system component, and it supersedes the earlier code at `\dev\Code\CryEngine\LmbrAWS\Configuration\ClientManagerImpl`. At runtime the component reads the `<deployment_name>.player.awsLogicalMappings.json` and `<deployment_name>.server.awsLogicalMappings.json` files off disk.

### The Mappings Component EBus

An [EBus](ebus-intro.md) backs the mappings component; you'll find it at `dev\Code\CryEngine\CryCommon\CloudCanvas\CloudCanvasMappingsBus.h`. Whenever the Cloud Gem Framework issues a call to a service API, it leans on this EBus to convert the service name into its ARN. The calls this EBus exposes are shown in the code below.

```
// Given the friendly name of the resource, return the ARN (physical name).
virtual AZStd::string GetLogicalToPhysicalResourceMapping(const AZStd::string& logicalResourceName) = 0;

// Set a friendly (logical) to ARN (physical) mapping for the specified resource type.
virtual void SetLogicalMapping(AZStd::string resourceType, AZStd::string logicalName, AZStd::string physicalName) = 0;

// Return all mappings that have the specified type (for example, AWS::Lambda::Function or Custom::ServiceApi).
virtual AZStd::vector<AZStd::string> GetMappingsOfType(const AZStd::string& resourceType) = 0;

// Return all mapping data.
virtual MappingData GetAllMappings() = 0;

// Load mappings from disk.
virtual bool LoadLogicalMappingsFromFile(const AZStd::string& mappingsFileName) = 0;

// If the protected flag is set in the mapping, the following function returns true.
// Because protected resources are likely to be live and customer facing, users should be
// warned accordingly and given the option not to connect.
virtual bool IsProtectedMapping() = 0;

// Set the mapping to protected.
 virtual void SetProtectedMapping(bool isProtected) = 0;
```

Reaching down to this low level of mappings is rarely necessary. ScriptCanvas and FlowNodes both take friendly names and resolve them into ARNs on their own before issuing any AWS request.

### Using Mappings in AWS Flow Nodes

Mappings apply to any AWS flow node that exposes a `TableName` (DynamoDB), `FunctionName` (Lambda), `QueueName` (Amazon SQS), `TopicARN` (Amazon SNS), or `BucketName` (Amazon S3) port. Give the port a value shaped like *{resource-group}*.*{resource}*, in which *{resource-group}* is the resource group that declares the resource and *{resource}* is the resource name as listed in the *Resources* section of that group's `resource-template.json` file.

### Using Mappings in Lambda Functions

A Lambda function that belongs to a resource group frequently has to reach other resources declared by the same group. For that to work, the function's code needs some means of turning a friendly resource name into the real name used in AWS API calls. The `LambdaConfiguration` resource supplies those mappings to the Lambda code along with other settings. See [LambdaConfiguration](cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) for further detail.

## Player Identity

### Player Identity

Any Lumberyard game that connects to the cloud has to call AWS APIs (whether through the C++ AWS SDK or the AWS flow nodes) under AWS credentials that grant exactly the access it needs. To obtain those credentials, Cloud Canvas turns to an [Amazon Cognito identity pool].

One advantage of an Amazon Cognito identity pool is that it hands each individual player a distinct identity. That identity becomes the key for tying a player to their saved games, high scores, or whatever else you keep in DynamoDB tables, Amazon S3 buckets, or elsewhere. With the Player Account Cloud Gem in play, the identity is further mapped to an account ID you can use in its place.

Both unauthenticated and authenticated identities are supported by Amazon Cognito identity pools. An unauthenticated identity is bound to one device, such as a PC, tablet, or phone, and carries no user name or password.

An authenticated identity, by contrast, is bound to a player's identity as established by an outside identity provider, for example Amazon, Facebook, or Google, or by an Amazon Cognito user pool. That lets Amazon Cognito hand the game one consistent player identity wherever the player plays, so their saved games, high scores, and other data essentially travel with them from one device to the next.

Anonymous (unauthenticated) and authenticated player identities are both supported by Cloud Canvas. Reaching for the Player Account Cloud Gem is the simplest route to authentication. Supporting authenticated identities from other providers is harder and calls for extra setup and code.

### Anonymous (Unauthenticated) Player Login

With Lumberyard version 1.11, what used to be the identity system inside an LmbrAWS CryEngine module (`\dev\Code\CryEngine\CryCommon\LmbrAWS`) was reworked into a `CloudCanvasPlayerIdentityComponent` (`\dev\Gems\CloudGemFramework\vN\Code\Source\PlayerIdentity.*`). That component runs as a required system component supplied by the CloudGemFramework Gem. The following call kicks off the Cloud Canvas client configuration system automatically:

```
EBUS_EVENT_RESULT(appliedConfiguration, CloudGemFramework::CloudCanvasPlayerIdentityBus, ApplyConfiguration)
```

Alternatively, you can use a Cloud Canvas `(AWS):Configuration:ApplyConfiguration` flow node. An anonymous identity that already exists is pulled from the local identities cache. When the cache holds no anonymous identity, the pool issues a fresh one. That identity cache sits in an `.aws/.identities` file inside the user's home directory.

### Authenticated Player Login

Before you can wire up authenticated player identities for your game with Cloud Canvas, you need a grasp of Amazon Cognito's Enhanced (Simplified) Authflow. For information, see the article [Authentication Flow] in the [Amazon Cognito Developer Guide].

Logging in an authenticated player identity is a more involved affair than the anonymous path. For Amazon Cognito user pools, the Player Account Cloud Gem takes care of it. With other providers, the login flow demands extra setup on top of what Cloud Canvas gives you out of the box.

Authenticated player login fires automatically once the Cloud Canvas client configuration system gets initialized by the following call:

```
EBUS_EVENT_RESULT(appliedConfiguration, CloudGemFramework::CloudCanvasPlayerIdentityBus, ApplyConfiguration)
```

Alternatively, the process can occur by using a Cloud Canvas `(AWS):Configuration:ApplyConfiguration` flow node. When the local identities cache already holds an authenticated identity, that identity loads and, if necessary, its access token is renewed using the stored refresh token. With no existing identity present, the system reverts to the anonymous identity for its AWS calls.

You'll find the code behind the authenticated login flow in the `\dev\Gems\CloudGemFramework\vN\Code\Source\Identity` directory. Here is what those files do.
+ **`ResourceManagementLambdaBasedTokenRetrievalStrategy.cpp`** – Implements the token exchange process that calls the `PlayerAccessTokenExchange` Lambda function.

+ **`TokenRetrievingPersistentIdentityProvider.cpp`** – An implementation of the `PersistentCognitoIdentityProvider` interface that is defined in the AWS SDK. The implementation uses `ResourceManagementLambdaBasedTokenRetrievalStrategy` instances to implement the token exchange process.

### Configuring a Cognito Identity Provider (Cognito User Pool)

For attaching Amazon Cognito user pools and tying them to an Amazon Cognito identity pool, Cloud Canvas offers the [Custom::CognitoUserPool](cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-cognito-identity-pool) resource. That custom resource is what the [Player Account Cloud Gem](cloud-canvas-cloud-gem-player-account.md) draws on. It additionally exposes an EBus interface, giving you a way to drive the user pool together with the sample level and its in-game menu.

## Create IAM Users and Groups to Administer Cloud Canvas Teams

### Create IAM Users and Groups to Administer Cloud Canvas Teams

To govern how your team members reach AWS resources, you create IAM users, gather them into a group, and then attach the right Cloud Canvas customer managed policies to that group. Cloud Canvas builds policies for your IAM users that are tighter than an administrator's, and you can apply them so team members don't run up charges without administrator sign-off.

**To create IAM users and a user group with managed policies**

1. Sign in to the AWS Management Console with your *CloudCanvasAdmin* credentials. See [Inspect Your Resources in AWS](cloud-canvas-tutorial-inspect.md).

1. Do one of the following:
   + In the **AWS services** search box, enter **IAM**, and then click **IAM**.
   + Expand **All services** and under **Security, Identity & Compliance**, click **IAM**.

1. In the navigation pane, click **Users**.

1. Click **Add user**.

1. On the **Add user** page, in the **User name** box, enter an IAM user name for a team member.

Allowed in the user name are letters, digits, plus (+), equal (=), comma (,), period (.), at (@), underscore (-), and hyphen (-). Casing doesn't matter, and it can run up to 64 characters.

1. For each additional user, click **Add another user**, and then enter a user name.

1. Under **Select AWS access type**, select **Programmatic access** and/or **AWS Management Console access**, depending on the access that you want each user to have.

Choose **AWS Management Console access** and the **Console password** and **Require password reset** options show up.
   + **Console password** – Either type in a password yourself or let one be auto-created for you (the default).
   + **Require password reset** – Forces each user to set a new password the first time they log in afterward. It comes selected by default.

1. Click **Next: Permissions**.

1. Click **Create group** to create an IAM group for your new users.

1. On the **Create group** page, for **Group name**, enter a name for the group (for example, *CloudCanvasDevelopers*).

Allowed in the group name are letters, digits, plus (+), equal (=), comma (,), period (.), at (@), underscore (-), and hyphen (-). Casing doesn't matter, and it can run up to 128 characters.

1. Locate the IAM customer managed policy Cloud Canvas generated on your behalf by clicking **Filter policies** and then choosing **Customer managed**.

1. Check off whichever policies belong on the group. The table below is there to help you work out which ones to add.
****
[[See the AWS documentation website for more details]]

1. Click **Create group**.

1. Click **Next: Review**. The **Review** page lists the user names that you created and summarizes the permissions that are to be granted.

1. Click **Create users**.

With your users successfully created, you can read off the access key ID, secret access key, and auto-generated password for each new one. You also have the option to email users their instructions for signing in to the AWS Management Console.

1. Click **Download .csv** to download a `.csv` file that has the keys for all the users that you created. Make sure you preserve the credentials in a safe place.
**Important**
Beyond this point, the AWS Management Console won't show you the secret access key again. It's on you to get each user their keys securely.
Keeping your team and your AWS account safe is your job as an administrator. Some best practices and options for handling your team's access keys are laid out by Amazon on the [Managing Access Keys for IAM Users] page in the *IAM User Guide*, and you're urged to read it closely.

1. Click **Close**.

After that, have your team members open Lumberyard Editor and set up their AWS profiles using the credentials you handed out.

**To have users create AWS profiles**

1. In Lumberyard Editor, have each user choose **AWS**, **Credentials manager**.

1. Have the user enter a new profile name and his or her access and secret access keys.
**Important**
 Impress on your users how important it is to keep their keys secure and never share them.

For details on how many groups and users an AWS account allows, see [Limitations on IAM Entities and Objects] in the *IAM User Guide*.
