# Command Reorganization, Cloud Canvas Gameplay Design And Engineering Guide, Using Resource Manager In Game Design, Deleting Cloud Canvas Deployments And Their Resources ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Command Reorganization; Cloud Canvas Gameplay Design and Engineering Guide; Using Resource Manager in Game Design; Deleting Cloud Canvas Deployments and Their Resources; Implementing Connected Features with Cloud Canvas; Game Metrics Cloud Gem; Cloud Gems Overview; Pricing; Using Protected Deployments.

## Command Reorganization

### Command Reorganization

With Lumberyard 1.9, the set of commands the `lmbr_aws` command line tool offers was rearranged. The old commands keep working but could be dropped in a later release.

The table below maps each old command onto its replacement. A handful of single commands were broken into two or more for clarity and convenience, which is noted where it happens. Details on the commands appear in [Using the Cloud Canvas Command Line](cloud-canvas-command-line.md).

****

| Previous Command | New Command |
| --- | --- |
| add-login-provider | login-provider add |
| add-profile | profile add |
| add-resource-group | resource-group add |
| clear-parameter | parameter clear |
| create-deployment | deployment create |
| create-project-stack | project create |
| default-deployment | deployment default |
| default-profile | profile default |
| delete-deployment | deployment delete |
| delete-project-stack | project delete |
| get-function-log | function get-log |
| import-resource | resource-importer import-resource |
| list-deployments | deployment list |
| list-importable-resources | resource-importer list-importable-resources |
| list-mappings | mappings list |
| list-parameters | parameter list |
| list-profiles | profile list |
| list-resource-groups | resource-group list |
| list-resources | `project list-resources` `deployment list-resources` `resource-group list-resources` The `list-resources` command supported `--deployment` and `--resource-group` arguments. The `project list-resources` command matches `list-resources` run without the `--deployment` and `--resource-group` arguments. The `deployment list-resources` command matches `list-resources` run with only the `--deployment` argument. The `resource-group list-resources` command matches `list-resources` run with both the `--deployment` and `--resource-group` arguments. |
| protect-deployment | deployment protect |
| release-deployment | deployment release |
| remove-login-provider | login-provider remove |
| remove-profile | profile remove |
| remove-resource-group | resource-group remove |
| rename-profile | profile rename |
| set-parameter | parameter set |
| update-deployment-access-stack | deployment update-access |
| update-login-provider | login-provider update |
| update-mappings | mappings update |
| update-profile | profile update |
| update-project-code | project update-code |
| update-project-stack | project upload You can use `project update` instead of `project upload`. |
| upload-lambda-code | function upload-code |
| upload-resources | `deployment upload` `resource-group upload ` The `upload-resources` command supported a `--resource-group` argument. The `deployment upload` command matches `upload-resources` run without the `--resource-group` argument. The `resource-group upload` command matches `upload-resources` run with the `--resource-group` argument. You can use `deployment update` and `resource-group update` instead of `deployment upload` and `resource-group upload`. |

### Argument Aliases

For convenience, the following common arguments picked up aliases.

****

| Argument | Alias Equivalent |
| --- | --- |
| --assume-role | -R |
| --confirm-aws-usage | -C |
| --deployment | -d |
| --function | -f |
| --log-stream-name | -l |
| --parameter | -p |
| --profile | -P |
| --resource-group | -r |
| --value | -v |

## Cloud Canvas Gameplay Design and Engineering Guide

### Cloud Canvas Gameplay Design and Engineering Guide

With Cloud Canvas's deployments, resource groups, and cloud gems (your own or someone else's), you can design and engineer the cloud-connected parts of your game.

**Topics**
+ [Cloud Canvas Tools in Lumberyard Editor](cloud-canvas-ui-intro.md)
+ [Managing Cloud Canvas Profiles](cloud-canvas-ui-credentials-manager.md)
+ [Using Resource Manager in Game Design](cloud-canvas-gpg-rm.md)

## Using Resource Manager in Game Design

### Using Resource Manager in Game Design

Cloud Canvas Resource Manager lets you activate deployments, try out mappings, work with protected deployments, and remove deployments and resources.

For details, follow the links below in the [Working with Deployments](cloud-canvas-ui-rm-deployments.md) section of the Cloud Canvas documentation.
+ [Making a Cloud Canvas Deployment Active](cloud-canvas-ui-select-deployment.md)
+ [Testing Different Mappings](cloud-canvas-testing-different-mappings.md)
+ [Using Protected Deployments ](cloud-canvas-protected-deployments.md)
+ [Deleting Cloud Canvas Deployments and Their Resources](cloud-canvas-how-to-delete-deployments.md)

## Deleting Cloud Canvas Deployments and Their Resources

### Deleting Cloud Canvas Deployments and Their Resources

To strip Cloud Canvas functionality from your Lumberyard project, along with the AWS resources behind it, reach for either **Cloud Canvas Resource Manager** or the Cloud Canvas command line.

**Warning**
Leave these actions to administrators only. Removing every AWS resource that Cloud Canvas manages for your Lumberyard project cuts off your players from all of the Cloud Canvas resource groups that drive your game's cloud-connected features.

**To use Cloud Canvas Resource Manager to delete Cloud Canvas deployments and their resources**

1. When Lumberyard is under source control, confirm that the `<root>\<game>\AWS\project-settings.json` file is checked out and writeable.

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Cloud Canvas Resource Manager**.

1. Within the **Cloud Canvas configuration** navigation pane, expand **Administration (advanced)** and then **Deployments**. The project's deployments are then listed.

1. Pick the deployment you want gone and click **Delete deployment**.
![[Image NOT FOUND]]

1. At the confirmation prompt, click **Yes** to kick off removing the deployment's resources from AWS. Give it a few minutes to run.

1. To clear every one of the project's resources from AWS, repeat these same steps for each of the project's deployments.

**To use the command line to delete Cloud Canvas deployments and their resources**

1. When Lumberyard is under source control, confirm that the `<root>\<game>\AWS\project-settings.json` file is checked out and writeable.

1. Open a command line prompt and switch to your Lumberyard `\dev` directory.

1. Find the project's deployment names by running this command:

```
   lmbr_aws deployment list
   ```

1. For each deployment you intend to remove, run the following command:

```
   lmbr_aws deployment delete --deployment <deployment name>
   ```
**Note**
To pull every bit of Cloud Canvas functionality out of your project, run the `delete-deployment` command against all of the deployments that `list-deployments` reported. Then tear down the project stack as the next step covers.

1. Once all deployments are gone, you can remove the resources Cloud Canvas relies on to manage your project by running this command:

```
   lmbr_aws project delete
   ```

That clears out every AWS resource tied to your Cloud Canvas project.

## Implementing Connected Features with Cloud Canvas

### Implementing Connected Features with Cloud Canvas

**Topics**
+ [Features](#cloud-canvas-overview-features)
+ [Example Uses](#cloud-canvas-overview-example-uses)
+ [Tools](#cloud-canvas-overview-tools)
+ [Knowledge Prerequisites](#cloud-canvas-overview-prereq-knowledge)
+ [Cloud Canvas Overview](cloud-canvas-overview.md)
+ [Cloud Gems](cloud-canvas-cloud-gems-intro.md)
+ [Cloud Canvas Gameplay Design and Engineering Guide](cloud-canvas-game-play-design-guide-intro.md)
+ [Cloud Canvas Software Engineering Guide](cloud-canvas-soft-eng-intro.md)
+ [Administering Cloud Canvas](cloud-canvas-administering-intro.md)
+ [Using the Cloud Canvas Command Line](cloud-canvas-command-line.md)

Tightly woven into AWS, Cloud Canvas is a collection of tools and solutions (cloud gems, resource groups, script canvas nodes) built around two central goals:

1. Let you stand up cloud-connected features easily, so your attention stays on innovation rather than undifferentiated backend plumbing.

1. Let you craft remarkable new experiences that the on-demand, worldwide storage and compute of AWS make achievable.

Using Cloud Canvas, adding a cloud-connected feature to your game can take as little as 30 minutes. One engineer can pull it off, leaving the rest of your team free to focus on innovation and player experience.

### Features

A broad set of useful features comes with Cloud Canvas:
+ [Cloud gems](cloud-canvas-cloud-gems-intro.md) covering cloud-connected capabilities, among them Message of the Day, Leaderboards, and Dynamic Content. You can drop these cloud gems in as-is with a few clicks, or treat them as samples that seed your own development and ideas.
+ The [Cloud Gem Framework](cloud-canvas-cloud-gem-framework-intro.md), the foundation cloud gems sit on, lets you bring in prepackaged cloud-connected features in a few clicks. The Cloud Gem Framework is also what you use to [build your own cloud gems](cloud-canvas-cgf-getting-started-create-gem.md).
+ Tools that let a team build a game carrying cloud-connected features.
+ A [CloudGemAWSScriptBehaviors](cloud-canvas-cgf-aws-behavior-context-reflections.md) gem surfacing AWS services such as Amazon S3, Amazon Cognito, AWS Lambda, and HTTP utilities to script.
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

For Cloud Canvas tutorials, see [Tutorial: Getting Started with Cloud Canvas](cloud-canvas-tutorial.md) and [Lumberyard Tutorials].

### Tools

Any of the following give you access to Cloud Canvas functionality:
+  **Cloud Canvas C++ APIs** – For software development.
+ **[Using the Cloud Canvas Command Line](cloud-canvas-command-line.md)** – For managing resource groups, mappings, deployments, and projects.
+  **[Cloud Canvas Tools in Lumberyard Editor](cloud-canvas-ui-intro.md)** – For managing AWS resources, deployments, and credentials, and for jumping straight to the AWS consoles that Cloud Canvas supports.

### Knowledge Prerequisites

To get the most from Cloud Canvas, you need the following:
+ **An understanding of [AWS CloudFormation Templates]** – The [AWS CloudFormation] service is what Cloud Canvas leans on to create and manage AWS resources. We aim for Cloud Canvas to keep how much you must know about AWS CloudFormation, and AWS broadly, to a minimum.
+ **Familiarity with [JSON]** – Cloud Canvas relies on JSON to hold configuration data, AWS CloudFormation Templates included. For now, you'll want to know this text format to operate the Cloud Canvas resource management system. There's a JSON tutorial [here].

## Game Metrics Cloud Gem

### Game Metrics Cloud Gem

****

| --- |
|  This cloud Gem is deprecated and no longer supported. Part of its functionality is broken since it depended on the Cloud Gem Portal, which Lumberyard 1.28 removed. Documentation covering this Gem from earlier Lumberyard versions is available in the [Documentation Archive].  |

The Game Metrics cloud gem lets you gather event data about player behavior, which you can then analyze or use to set off event actions. Under the hood, the Cloud Gem Framework service API takes in events, Amazon S3 stores the data, Amazon Athena runs the queries, and Amazon QuickSight draws the visuals.

Enabling this gem gives you the ability to do the following:
+ See realtime data on the users currently playing the game.
+ Query and report on player behavior across time.
+ Picture player activity within the game world.
+ Capture player events even when players are offline.

**Note**
The Game Metrics cloud gem works only in regions that support FIFO. For details, refer to [Amazon SQS FIFO (First-In-First-Out) Queues] in the *Amazon Simple Queue Service Developer Guide*.

**Example Overview**
The diagram below shows how AWS services handle game events.

![[Create gameplay events with the Metrics Sample level.]]

Whenever events come out of your game, here is what takes place:

1. REST requests carrying events land first at the Amazon API Gateway Lambda handler named `FIFO_producer` (producer). The producer splits the request into smaller pieces so each upload stays within 256KB, the largest payload an SQS message accepts. Since one event, attributes and all, can't go beyond 256KB, the producer raises an error on any event that does.

1. An SQS message gets handled by a Lambda process named `FIFO_consumer` (consumer).

1. The consumer fires every five minutes and clones itself whenever either of these holds:
   + SQS queue growth tops 5%, a check that runs every 15 seconds.
   + SQS queue count climbs past 3000 messages.

Within its five-minute lifespan the consumer works through as many SQS messages as it can, rolls up same-type events into one parquet file, and writes that file to a particular S3 key.

1. A separate Lambda function named `amoeba_generator` fires every 20 minutes and merges all files under one key path into a single file. Doing so maximizes IO (input/output) throughput when the database loads the files. AWS Glue crawlers comb the data bucket and work out a shared schema; that schema defines the tables Athena draws on.

1. Through AWS Glue, the S3 files become queryable by Athena. AWS Glue refreshes Athena's database schema once an hour. The S3 event data is partitioned (indexed) by the hour, so the finest granularity available when querying Athena partitions is hourly.
**Note**
Querying along partitions can cut costs sharply and speed queries up. For details, refer to [Partitioning Data] in the *Amazon Athena User Guide*.

By default, the Game Metrics cloud gem ships with these Athena partitions:

****

| Partitions | Description |
| --- | --- |
| `p_event_name` | Name of the event. |
| `p_server_timestamp_strftime ` | Server time stamp (UTC) of the event in the format %Y%m%d%H0000. |
| p_server_timestamp_year | Year of the server time stamp (UTC). |
| p_server_timestamp_month | Month of the server time stamp (UTC). |
| `p_server_timestamp_day` | Day of the server time stamp (UTC). |
| p_server_timestamp_hour | Hour of the server time stamp (UTC). |
| p_event_source | Data source of the event. The default value is "cloudgemmetric" or "cloudgemdefectreporter". |
| `p_client_build_identifier` | Build identifier associated with the event. |
| `p_data_sensitivity` | Encryption level of the data. |
| `p_event_schema_hash` | Hash of the event schema. |

## Cloud Gems Overview

### Cloud Gems Overview

A Lumberyard [gem](gems-system-gems.md) is a self-contained bundle of particular functionality and assets. Everything you need to fold that functionality into your project comes inside the gem.

Lumberyard **cloud** gems are Lumberyard [gems](gems-system-gems.md) that bring AWS functionality to a game. A fuller way to define a cloud gem might run like this:

A **cloud** gem is a self-contained bundle of particular **cloud-connected** functionality, assets, and **AWS resource definitions**. Everything you need to fold that **cloud-connected** functionality into your project comes inside a **cloud** gem.

### Cloud Gems Included with Lumberyard

A good many cloud gems come with Lumberyard, ready to enable for your game project. The roster of cloud gems shipped with Lumberyard appears in [Cloud Gems](cloud-canvas-cloud-gems-intro.md). For how to turn cloud gems on in your project, see [Enabling Gems](gems-system-using-project-configurator.md).

### Cloud Gem Framework

The Cloud Gem Framework is a software development kit (SDK) bundled with Lumberyard. Use it to build the cloud gems Lumberyard ships with, and your own cloud gems as well. For details, see [Cloud Gem Framework](cloud-canvas-cloud-gem-framework-intro.md).

## Pricing

### Pricing

Cloud Canvas leans on AWS CloudFormation templates to roll AWS resources out to your account. There's no extra charge for Cloud Canvas or AWS CloudFormation itself, though using the associated AWS services may run up charges. You pay for the AWS resources Cloud Canvas and AWS CloudFormation create just as if you'd built them by hand. You're billed only for what you use as you use it. No minimum fees apply, no upfront commitments are required, and most services come with a free tier.

For pricing on the AWS services Cloud Canvas supports, follow the links below.

[Amazon Cognito Pricing]

[Amazon DynamoDB Pricing]

[AWS Lambda Pricing]

[Amazon S3 Pricing]

[Amazon SNS Pricing]

[Amazon SQS Pricing]

For pricing across every AWS service, head to the [Cloud Services Pricing] page.

## Using Protected Deployments

### Using Protected Deployments

Cloud Canvas lets you flag particular deployments as protected. That protected status raises the bar against users like programmers, testers, or game developers accidentally hooking a development game client up to live resources.

When someone launches a protected game, a message box warns them that they're about to use a protected deployment. They then get the chance to back out before any potentially damaging data goes across.

The protection feature deliberately relies on a message box that "breaks" automation. Should the scripts running your tests be set to use a protected deployment, the Lumberyard client stalls until a human steps in.

### When Protected Deployments Are Detected

Run a game from Lumberyard Editor and protection is always caught. Run a game from a Windows launcher and protection is caught only while the launcher runs in debug mode.

### Marking a Deployment as Protected

For now, you have to set protection through the `lmbr_aws` command line tool with the `protect-deployment` command.

The `protect-deployment` command takes the parameters below.

`--set <deployment_name>` – Marks the deployment as protected.

`--clear <deployment_name>` – Marks the deployment as not protected.

`--show` - Lists the deployments currently protected.

To see the protected status of deployments, the `list-deployments` or `list-mappings` command works too.

### Viewing Protected Status in Cloud Canvas Resource Manager

Cloud Canvas Resource Manager lets you see, though not alter, the protected status of deployments. The ability to change that status from Lumberyard Editor is slated for a later release.

**Note**
Flagging a deployment as protected won't stop you from deploying or deleting resources via Cloud Canvas Resource Manager or the `lmbr_aws` command line tool; all it does is switch on the warning. So take care not to make needless changes to critical deployments. A fuller model for protecting deployments is planned for a future Lumberyard version.
