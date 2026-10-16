# Implementing Connected Features with Cloud Canvas

<a id="source-implementing-connected-features-with-cloud-canvas"></a> <a id="source-implementing-connected-features-with-cloud-canvas-1"></a> <a id="source-features"></a> <a id="source-example-uses"></a> <a id="source-tools"></a> <a id="source-knowledge-prerequisites"></a>

**Topics**
+ [Features](implementing-connected-features-with-cloud-canvas.md)
+ [Example Uses](implementing-connected-features-with-cloud-canvas.md)
+ [Tools](implementing-connected-features-with-cloud-canvas.md)
+ [Knowledge Prerequisites](implementing-connected-features-with-cloud-canvas.md)
+ [Cloud Canvas Overview](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-overview.md)
+ [Cloud Gems](framework/cloud-gems.md)
+ [Cloud Canvas Gameplay Design and Engineering Guide](cloud-canvas-gameplay-design-and-engineering-guide.md)
+ [Cloud Canvas Software Engineering Guide](cloud-canvas-software-engineering-guide.md)
+ [Administering Cloud Canvas](administering-cloud-canvas.md)
+ [Using the Cloud Canvas Command Line](command-line/using-the-cloud-canvas-command-line.md)

Tightly woven into AWS, Cloud Canvas is a collection of tools and solutions (cloud gems, resource groups, script canvas nodes) built around two central goals:

1. Let you stand up cloud-connected features easily, so your attention stays on innovation rather than undifferentiated backend plumbing.

1. Let you craft remarkable new experiences that the on-demand, worldwide storage and compute of AWS make achievable.

Using Cloud Canvas, adding a cloud-connected feature to your game can take as little as 30 minutes. One engineer can pull it off, leaving the rest of your team free to focus on innovation and player experience.

### Features

A broad set of useful features comes with Cloud Canvas:
+ [Cloud gems](framework/cloud-gems.md) covering cloud-connected capabilities, among them Message of the Day, Leaderboards, and Dynamic Content. You can drop these cloud gems in as-is with a few clicks, or treat them as samples that seed your own development and ideas.
+ The [Cloud Gem Framework](cloud-gems-overview.md), the foundation cloud gems sit on, lets you bring in prepackaged cloud-connected features in a few clicks. The Cloud Gem Framework is also what you use to [build your own cloud gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-getting-started-create-gem.md).
+ Tools that let a team build a game carrying cloud-connected features.
+ A [CloudGemAWSScriptBehaviors](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-aws-behavior-context-reflections.md) gem surfacing AWS services such as Amazon S3, Amazon Cognito, AWS Lambda, and HTTP utilities to script.
+ Tools for managing the AWS resources and permissions that govern how game developers and players reach them.
+ Handling of AWS deployments that keeps your development, test, and live resources walled off from each other.
+ Ways to authenticate players (both anonymous and authenticated). From all sorts of devices, players sign in with an Amazon, Facebook, or Google account to get at their game data.

### Example Uses

Think through the many ways Amazon Web Services can serve connected games:
+ Store and query game data such as player state, high scores, or world dynamic content: [Amazon S3] and [DynamoDB]
+ Fire events in real time and queue data for background processing: [Amazon SQS] and [Amazon SNS]
+ Run custom game logic in the cloud with no servers to provision or maintain: [AWS Lambda]
+ Run a daily gift system that follows player visits and rewards regular ones: [Amazon Cognito], [Amazon S3], [DynamoDB], [AWS Lambda]
+ Show a message of the day or news ticker delivering updates on in-game events: [Amazon Cognito], [Amazon S3], [AWS Lambda]

For Cloud Canvas tutorials, see [Tutorial: Getting Started with Cloud Canvas](tutorial-getting-started-with-cloud-canvas/prerequisites.md) and [Lumberyard Tutorials].

### Tools

Any of the following give you access to Cloud Canvas functionality:
+  **Cloud Canvas C++ APIs** – For software development.
+ **[Using the Cloud Canvas Command Line](command-line/using-the-cloud-canvas-command-line.md)** – For managing resource groups, mappings, deployments, and projects.
+  **[Cloud Canvas Tools in Lumberyard Editor](cloud-canvas-tools-in-lumberyard-editor.md)** – For managing AWS resources, deployments, and credentials, and for jumping straight to the AWS consoles that Cloud Canvas supports.

### Knowledge Prerequisites

To get the most from Cloud Canvas, you need the following:
+ **An understanding of [AWS CloudFormation Templates]** – The [AWS CloudFormation] service is what Cloud Canvas leans on to create and manage AWS resources. We aim for Cloud Canvas to keep how much you must know about AWS CloudFormation, and AWS broadly, to a minimum.
+ **Familiarity with [JSON]** – Cloud Canvas relies on JSON to hold configuration data, AWS CloudFormation Templates included. For now, you'll want to know this text format to operate the Cloud Canvas resource management system. There's a JSON tutorial [here].
