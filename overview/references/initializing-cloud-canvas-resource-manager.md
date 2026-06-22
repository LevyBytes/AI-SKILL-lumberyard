# Initializing Cloud Canvas Resource Manager, Working With Json Files, Understanding Cloud Canvas Resource Manager, Viewing The Cloud Canvas Progress Log ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Initializing Cloud Canvas Resource Manager; Working with JSON Files; Understanding Cloud Canvas Resource Manager; Viewing the Cloud Canvas Progress Log; Working with Project Stacks.

## Initializing Cloud Canvas Resource Manager

### Initializing Cloud Canvas Resource Manager

Whenever you trigger an operation that needs an AWS account and none is yet linked to your Lumberyard project, the **Initialize Cloud Canvas Resource Manager** dialog appears to collect the details it needs.

![[Initialize Cloud Canvas Resource Manager]]

**To initialize **Cloud Canvas Resource Manager****

1. When the prompt to initialize the **Cloud Canvas Resource Manager** appears, fill in the following:
   + For **Project stack name**, enter the name of an [AWS CloudFormation stack] you're about to create. That stack will hold the AWS resources **Cloud Canvas Resource Manager** uses for your project. Lumberyard defaults this to your project's name. The name you enter must not already belong to a stack in your AWS account for the region you pick.
   +  For **AWS Credentials**, choose from the available profiles or build a new one. With no [AWS profiles] yet present on your machine, a prompt appears requesting your AWS secret key together with your AWS access key. You can edit an existing profile here too.

Using Lumberyard with AWS means supplying administrative credentials for your AWS account, either directly or by way of an AWS profile. To learn how to get those credentials from AWS, see the [Tutorial: Getting Started with Cloud Canvas](cloud-canvas-tutorial.md).
   +  For **AWS region**, name the AWS data center that will house your resources. Pick a region that covers every AWS service your game relies on. The region also has to carry the Amazon Cognito service, which Lumberyard depends on for establishing player identity, plus AWS CloudFormation, the service Lumberyard turns to for building and maintaining resources. For more on what different regions offer, see [AWS Regions and Endpoints].

1. Click **Create** to begin the initialization. The [**Project stack**](cloud-canvas-ui-rm-project-stack.md) node becomes selected in the navigation tree, and the [**Progress log**](cloud-canvas-ui-rm-progress-log.md) in the detail pane tracks how the initialization is coming along.

## Working with JSON Files

### Working with JSON Files

A number of the nodes in the **Cloud Canvas Resource Manager** navigation pane stand for your project's JSON template or settings files. What those files hold is covered thoroughly in [Resource Definitions](cloud-canvas-resource-definitions.md). Select one of these nodes in the navigation pane and the detail pane displays that file's contents. You're free to edit the file right inside the resource manager or to reach for an external editor; for more information, see [Editing Resource Manager Files](cloud-canvas-ui-rm-text-editing.md).

Within the navigation pane, certain template file nodes carry child nodes, each one standing for a single section of its parent's template file. Those child nodes make locating and editing the matching sections of the parent template file simpler. Whatever you change in a child node always gets written back to the matching section of the parent template file.

You'll find the following template inside each resource group under the **Resource Groups** node:

### resource-template.json

A **resource-template.json** node, along with a **lambda-function-code** child node, belongs to every resource group. The `resource-template.json` file lays out the group's resources; for more information, see [resource-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-resource-template). In the navigation pane, each node beneath **resource-template.json** stands for one of the resources declared in a section of the `resource-template.json` file.

These templates live under the **Administration (advanced)** node:

### project-settings.json

Project configuration data is held in the `project-settings.json` file. For more information, see [**project-settings.json**](cloud-canvas-resource-deployments.md#cloud-canvas-project-settings).

### project-template.json

The resources that **Cloud Canvas Resource Manager** itself uses are declared in the `project-template.json` file. For more information, see [project-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-project-template).

### deployment-template.json

For each of the project's resource groups, the `deployment-template.json` file lays out the AWS CloudFormation stack resources. For more information, see [deployment-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-deployment-template).

### deployment-access-template.json

The AWS CloudFormation stack resources that guard access to each deployment's resources are defined by the `deployment-access-template.json` file. For more information, see [deployment-access-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template) and [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### user-settings.json

User-specific settings live in the `user-settings.json` file. For more information, see [user-settings.json](cloud-canvas-resource-definitions.md#cloud-canvas-user-settings).

## Understanding Cloud Canvas Resource Manager

### Understanding Cloud Canvas Resource Manager

Developing a game is by nature a local pursuit. The code, assets, and other resources for your game sit in a local copy, and you build, test, and tweak them again and again right on your own computer.

The cloud works differently; it's foreign territory. You push resources "out there" that your game leans on, yet those resources don't reside on your computer. Working with and changing resources in the cloud doesn't play out the way it does for local ones.

That divide is exactly what **Cloud Canvas Resource Manager** spans. It lets you hold local *descriptions* of the AWS cloud resources your game requires while giving you ways to create and work with the real instances of those resources in AWS. Such a resource could take the form of an event-triggered piece of code, a storage bucket for files, or a table in a database.

![[Resource Manager]]

On team projects, the source code and assets you work with most likely originate in a source control system, and the changes you make reach everyone else on the project through it. Several people can work simultaneously on different versions ("branches") of the code and on different asset versions without stepping on one another.

When your game depends on cloud resources in AWS, multiple people working on the game at once may share those resources. At times you'll need different versions of them to coexist in the cloud. You'll also want to make sure the developers use the cloud resource version that lines up with the code and asset version they're building against.

![[Resource Manager in a team environment]]

Once the game ships, the players run a production copy while your team keeps a separate, private copy for bug fixes and new content.

There's more you'll want to handle:
+ Keep the in-development copies of game resources out of players' reach
+ Stop developers from introducing changes that might break the live, shipped game
+ Shield player data such as e-mail addresses so team members can't get at it without authorization

The toolkit **Cloud Canvas Resource Manager** gives you covers all of this. With it you can:
+ Keep on hand the descriptions of whichever AWS resources your game relies on
+ Spin up however many copies of those AWS resources your release and development teams call for
+ Lock down who is allowed to reach those resources

### The Role of AWS CloudFormation

Through **Cloud Canvas Resource Manager**, [AWS CloudFormation] is brought into Lumberyard's game development environment. With AWS CloudFormation, the descriptions of the AWS resources you need live in text-file templates that you check into source control and branch and merge just as you would your game's code and other assets. The moment you actually want those resources stood up in AWS, **Cloud Canvas ****Resource Manager** forwards the descriptions on to AWS CloudFormation, which reads the template files and then creates, updates, or removes AWS resources until reality lines up with what the descriptions specify.

![[How Resource Manager leans on AWS CloudFormation to build AWS resources]]

Resource manager lets you sort your descriptions into however many ***resource groups*** you like. A single group can capture all the resources a game feature needs, say a high score tracking system. For details, see [Resource Definitions](cloud-canvas-resource-definitions.md).

Resource manager also lets you stand up as many ***deployments*** of the resources as you require. You might keep one deployment for the dev team, a second for the QA team, and a third for the shipped game, or whatever other setup fits you. Every deployment holds a complete, independent instance of all the project's resources. Deployments are built on AWS CloudFormation ***stack*** resources. For details, see [Resource Deployments](cloud-canvas-resource-deployments.md).

Inside Lumberyard Editor you get to choose which deployment you want to work against. Build a "QA" deployment and test your game with it, for example, and Lumberyard Editor automatically routes your game code's resource references to the "QA" instance of those resources.

![[Choosing your deployment]]

Likewise, you get to designate which deployment the game's release builds should run against. For details, see [Resource Mappings](cloud-canvas-resource-mappings.md).

Every deployment ships with an AWS managed policy and an AWS role you can use to grant particular AWS users and groups access to that deployment. Players, for instance, are granted access to specific resources inside a deployment. For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### A Closer Look at AWS CloudFormation Stacks

A Cloud Canvas Resource manager project is built out of one or more AWS CloudFormation stacks, with each stack's template checked into the project's source control as a file.
+ Exactly one *project stack*, holding the resources that prop up Cloud Canvas Resource Manager itself. Its template, too, lives as a file under the project's source control.
+ However many *deployment stacks* you want. A deployment is a self-contained, full set of every resource the game calls for. Within each deployment stack sits a nested child stack per resource group, and all the deployment stacks share one AWS CloudFormation stack template.
+ For each deployment stack, a matching *deployment access stack*. The access stack lays out the resources, IAM Roles and Amazon Cognito Identity Pools among them, that govern entry to a deployment. It is split off from the deployment stack so that developers can revise the deployment stack without being able to touch the deployment's permissions.
+ However many *resource group stacks* you need. A resource group bundles together the resources tied to some particular game feature, and these stacks exist purely as children of deployment stacks. Every resource group carries its own stack template, which spells out that group's stack for each deployment.

To put numbers on it: with 3 deployments and 4 resource groups you end up with 12 resource group stacks, 3 deployment stacks, 3 deployment access stacks, and 1 project stack, 19 stacks in all. On the template side you'd have 7 stack templates, one for the project stack, one shared by all the deployment stacks, one shared by all the deployment access stacks, and one apiece for each resource group. The scenario is drawn out in the image that follows.

### Cloud Canvas Resource Management

Beyond its role as a bridge to Amazon Web Services, Cloud Canvas also assists in handling your resources. AWS can spin up and administer whatever cloud resources a given game resource group calls for. Once a resource group is implemented, Cloud Canvas deployments let you handle the resources across development, test, and live builds of your title.

### Defining the Resources

Cloud resources get created through AWS CloudFormation templates. [AWS CloudFormation] is an Amazon Web Service that lets you define, build, and administer AWS resources in a predictable, repeatable fashion via templates. Those templates are JSON-formatted text files in which you list the set of resources to be provisioned together as one unit (a stack).

Each resource within a template carries its own AWS CloudFormation definition where you supply the parameters controlling it. Although the templates themselves fall outside this topic's scope, the key point for now is that you could, say, write a template holding one Amazon DynamoDB table alongside two AWS Lambda functions. For a sample AWS CloudFormation template that builds an Amazon DynamoDB table, refer to the [AWS CloudFormation User Guide].

### Deployments

As you develop a new resource group, it may need testing by your quality assurance team. The aim is to hand the test team a usable version of the resource group while your own work continues in parallel. So that the matching resources of each version stay separate, Cloud Canvas lets you set up distinct deployments. A deployment is simply a separate instance of your product's features.

For the situation just described, you might stand up three deployments: one serving the development team, one for the test team, and one for live players. The resources in each deployment stay independent and may hold different data, since (for instance) you wouldn't want test-team entries showing up for actual players.

Cloud Canvas lets you administer every one of these deployments on its own and flip between them freely. Once you've made edits, Cloud Canvas can push the update to your feature or deployment and refresh the matching AWS resources.

### Team Workflow Using Deployments

Here is a sample workflow showing how Cloud Canvas deployments operate:

1. The test team finds a bug. You fix the bug in your Lambda code.

1. You switch to the dev deployment and upload the new version of the Lambda function. The Lambda code in the test and live deployments remain untouched for now, and they continue working as is.

1. After you are satisfied that the bug has been fixed, you update the Lambda code in the test deployment. The test team can now test your fix. The live deployment continues unchanged.

1. After the test team approves the fix, you update the live deployment, propagating the fix to your live players without requiring them to download a new version of the game.

### Managing Permissions Using Cloud Canvas

Handling permissions is a core piece of constructing a secure, cloud-connected game. Keeping permissions separate and distinct matters throughout the development, testing, and production phases. Permissions can be assigned to your dev and test teams, to the AWS resources the game relies on, and to the people who play it. The central aim is to lock down your game's AWS resources against hackers and other misuse.

With permissions you can pin down precisely who may perform which actions on the AWS resources that make up your game. Suppose, for instance, that a game feature uploads screenshots; you could create an Amazon S3 bucket to hold them. You might grant the game write access (sending files) to that bucket while withholding read access. That keeps curious users from peeking at whatever has been uploaded. Your team members, on the other hand, can be given read access so they can review and sign off on the files. Cloud Canvas also lets you tune permissions per deployment, so (for example) live and test deployments can carry separate permission sets.

As with features, permissions are defined using AWS CloudFormation templates. Those permissions take effect each time you push an update to your cloud resources through the Cloud Canvas resource management tools.

For more information, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

## Viewing the Cloud Canvas Progress Log

### Viewing the Cloud Canvas Progress Log

The **Cloud Canvas Resource Manager** **Progress log** reports how AWS CloudFormation stack updates are coming along. While an update runs, the progress log grows upward from the bottom of the detail pane so it can show the update's progress. Drag the divider line between the panes to change how much room the log takes up.

To hide the progress log, drag the divider downward.

## Working with Project Stacks

### Working with Project Stacks

Selecting the **Project stack** node in the **Cloud Canvas Resource Manager** navigation pane causes the detail pane to display details about the AWS CloudFormation stack currently in use by Cloud Canvas.

Note the following:
+ Selecting a project stack node with no AWS profile set up causes Lumberyard to ask you to supply one. Without a profile, Lumberyard cannot report the status of your project's resources. For more information, see [Managing Cloud Canvas Profiles](cloud-canvas-ui-credentials-manager.md).
+ Selecting the **Project stack** node before the project has been initialized for Cloud Canvas causes Lumberyard to ask you to initialize the project and build a project stack. For more information, see [Initializing Cloud Canvas Resource Manager](cloud-canvas-ui-rm-initialize.md).

### Project Stack Status Table

The **Project stack status** table reports the condition of the AWS CloudFormation stack that holds the resources your project's resource groups use.

This table has the following columns:

**Pending** – Flags cases where the local stack templates or code have been edited but not yet pushed to AWS. Hovering your mouse pointer over a value in this column reveals why the change is still pending. Following are the possible values:
+ **Create** – The stack is defined locally but has not been created in AWS.
+ **Update** – The stack's template and/or Lambda function code has been changed locally but not yet uploaded to AWS.
+ **Delete** – The stack has been removed from the local definitions but has not been deleted in AWS. If you are using a source control system, this status can indicate that a new stack has been added to the project. However, your local copy of the source control is out of date and doesn't contain the definition for the new stack.
+  **--** – No change is pending.

**Status** – The condition of the AWS CloudFormation stack. See [Understanding Resource Status Descriptions](cloud-canvas-ui-rm-resource-status-descriptions.md) for what the values in this column mean. For extra status detail, rest your pointer on the status indicator.

**Created** – When the stack was created.

**Updated** – When the stack's status was last refreshed.

**ID** - A shortened form of the stack's AWS ID. Rest your pointer on the truncated ID to view it in full.

### Upload Resources

Click **Upload resources** to begin modifying, creating, or deleting AWS resources so they line up with how you've defined them locally. A dialog box presents the changes that are about to take effect.

The change table carries the same columns as the stack resource status table, plus an **Impacts** column. When a change could affect your project's security, that **Impacts** column reads **Security**. Before kicking off any operation flagged with a security impact, you must check the option **It is OK that this will impact resource SECURITY**. Look over any security changes with care before applying them.

Likewise, before launching an operation that removes one or more resources, you must check the option **It is OK that this will permanently DELETE resources**.

### Stack Resources Table

The **Stack resources** table reports the condition of the resources your project relies on.

This table has the following columns:

**Pending** – Flags edits that have been made locally but not yet pushed to AWS. Hovering your mouse over a value in this column shows why the change is still pending. Following are the possible values:
+ **Create** – The resource is defined locally but has not been created in AWS.
+ **Update** – The resource has been changed locally but not yet uploaded to AWS.
+ **Delete** – The resource has been removed from the local definitions but has not been deleted on AWS. If you are using a source control system, this status can indicate that a new resource has been added to the project. However, your local copy of the source control is out of date and doesn't contain the definition for the new resource.
+  **--** – No change is pending.

**Resource Name** – The logical name of the resource.

**Type** – The kind of resource (for instance a Lambda function, an Amazon S3 bucket, or a custom resource).

**Status** – The resource's present condition. For what the possible status values mean, see [Understanding Resource Status Descriptions](cloud-canvas-ui-rm-resource-status-descriptions.md). For extra status detail, rest your pointer on the status.

**Timestamp** – When the most recent change happened.

**ID** - A shortened form of the stack's AWS ID. Rest your pointer on the truncated ID to view it in full.
