# Cloud Canvas Overview

<a id="source-cloud-canvas-overview-resource-mappings-player-identity-create-iam-users-and-groups-to-administer-cloud-canvas-teams"></a> <a id="source-overview"></a> <a id="source-cloud-canvas-overview"></a> <a id="source-cloud-canvas-overview-1"></a> <a id="source-prerequisites"></a> <a id="source-aws-cloud-canvas-and-lumberyard"></a> <a id="source-cloud-based-resources"></a> <a id="source-resource-groups"></a> <a id="source-aws-accounts"></a> <a id="source-lumberyard-cloud-canvas-and-cloud-gems"></a> <a id="source-amazon-web-services-supported-by-cloud-canvas"></a> <a id="source-file-storage-in-the-cloud"></a> <a id="source-databases"></a> <a id="source-executing-cloud-based-logic"></a>

Cloud Canvas is the tool for managing cloud resources and wiring your game into the AWS cloud. Grasping its concepts pays off for everyone on your team who touches the cloud-connected parts of your game, designers, programmers, and testers alike.

What this section walks through:
+ What Cloud Canvas is and how it ties into your AWS account
+ The set of Amazon Web Services that Cloud Canvas backs
+ The way Cloud Canvas eases managing your resources
+ How cloud gems let your game talk to the cloud

### Prerequisites

Come into this topic with a working grasp of the [Lumberyard engine](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-intro.md).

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

Cloud Canvas is a Lumberyard Gem (extension) that lets your Lumberyard games communicate with AWS resources. To fold communication with Amazon Web Services straight into your game logic, lean on [cloud gems](../framework/getting-started-with-the-cloud-gem-framework.md).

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
