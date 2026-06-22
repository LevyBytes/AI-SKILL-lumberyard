# Working With Resource Groups, Importing Resource Definitions Into Cloud Canvas, Understanding Resource Status Descriptions, Editing Resource Manager Files ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Working with Resource Groups; Importing Resource Definitions into Cloud Canvas; Understanding Resource Status Descriptions; Editing Resource Manager Files; Making a Cloud Canvas Deployment Active; Troubleshooting.

## Working with Resource Groups

### Working with Resource Groups

Resource groups specify the AWS resources needed by cloud-connected game features like high score tables. You define each resource group on your local machine and then upload it to AWS, where the features you named are provisioned in the cloud.

The **Cloud Canvas Resource Manager** lets you handle resource groups all together or one at a time. You can build a resource group locally, list the AWS resources you want it to include, and then upload that definition so it's created in AWS. This document walks you through using **Cloud Canvas Resource Manager** for these and other resource-group tasks.

### Managing Resource Groups

To review the status of the resource groups in your project's current deployment, click **Resource Groups** in the **Cloud Canvas configuration** navigation pane. Note the following:
+ Selecting **Resource Groups** with no AWS profile set up causes Lumberyard to ask you to supply one. Without a profile, Lumberyard cannot report the status of your project's resources. For more information, see [Managing Cloud Canvas Profiles](cloud-canvas-ui-credentials-manager.md).
+ Selecting **Resource Groups** when deployments exist but none is active causes Lumberyard to ask you to pick one. For more information, see [Making a Cloud Canvas Deployment Active](cloud-canvas-ui-select-deployment.md).

The **Resource Groups **detail pane lists the resource groups in your current deployment:

The **Resource Groups** detail pane has the following options:

**Upload all resources**
Kicks off the process of adjusting your AWS resources as needed so they match every definition across all your local resource groups. As the update runs, resource groups whose **Pending** status reads **Create** shift to a **Status** of **Create complete**. The update might take a few minutes.

Note the following:
+ If you haven't yet paired your Lumberyard project with an AWS account for the resources you intend to upload, Lumberyard asks you to do so. Preparing your Lumberyard project for AWS requires that you be an administrator of the AWS account you use. For more information, see [Initializing Cloud Canvas Resource Manager](cloud-canvas-ui-rm-initialize.md).
+ Once the project is initialized, Lumberyard asks you to create a deployment for it. A deployment builds all the AWS resources named in your resource group definition.

For more information, see [Create Deployment ](cloud-canvas-ui-rm-deployments.md#cloud-canvas-ui-rm-create-deployment).

**Add resource group**
Adds a fresh resource group definition to your Lumberyard project. A resource group definition stands for one game feature, such as a high score system. The definition lists the AWS resources that feature will draw on.
Clicking **Add resource group** opens the **New resource group** dialog:

Provide the following information:
+  **Resource group name** – The resource group's name, which must be alphanumeric. Lumberyard uses this name to create an AWS CloudFormation stack resource definition in the [deployment-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-deployment-template) file.
+  **Example resources** – (Optional) Decide whether to bundle example resources into the resource group. The examples let you see how resources get defined in a group, or you can adapt them into a working feature for your project.

**Resource group status**
Reports the AWS CloudFormation stack status for each resource group in the active deployment. **Resource group** shows the resource group name. For what the rest of this table's fields mean, see [Stack Resources Table](cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](cloud-canvas-ui-rm-project-stack.md) section.

**Progress log**
Reports the progress of AWS CloudFormation stack updates. For more information, see [Viewing the Cloud Canvas Progress Log](cloud-canvas-ui-rm-progress-log.md).

### Managing Individual Resource Groups

Every child node beneath **Resource Groups** stands for one resource group in your Lumberyard project. Select any of them and the detail pane displays that resource group's status.

### Adding Resources to a New Resource Group

A freshly created resource group has no AWS resource definitions in it yet. Use the **Add resource** option to add one:

#### Importing Resources

You can also click **Import resource** to bring in an AWS resource that already lives in your AWS account. For more information, see [ Importing Resource Definitions into Cloud Canvas](cloud-canvas-ui-rm-resource-importer.md).

#### Creating Resources in AWS

The resource definitions you add exist only locally and merely describe the AWS resources you intend to use. The resources themselves stay uncreated in AWS until you click **Create resources**:

### Individual Resource Group Status

A resource group's status pane is where you manage that resource group.

Alongside **Add resource** and **Import resource**, a resource group's status pane offers these options:

**Upload Lambda code**
Pick this option to push Lambda function code without refreshing the whole project stack.

**Upload resources**
Once you've created one or more resource definitions, click **Upload resources** to begin building those resources in AWS. Resource creation follows the local resource definitions you set up with the **Add resource** option.

As the update runs, the resources whose **Pending** status reads **Create** shift to a **Status** of **Create complete**.

**Remove resource group **
Click **Remove resource group** to drop the selected resource group from your local configuration.

To erase the actual resources from AWS, use the **Delete resources** option covered in the next section.
Removing a resource group does not wipe its configuration data off the local disk. As long as that data remains on disk, you can bring the resource group back by adding a new one with the same name.

**Delete resources**
The **Delete resources** option shows up once you've dropped a resource group from your local configuration (for example, via **Remove resource group**) while the resources it defined still exist in AWS.

When you click **Delete resources**, Lumberyard asks you to confirm deleting the AWS resources for whichever deployment is currently active in Lumberyard Editor. You must check the **It is OK that this will permanently DELETE resources** box before **Yes** becomes available.

After you click **Yes**, the deletion operation might take several minutes to complete.

**Stack resources**
The **Stack resources** table reports the condition of each AWS resource you defined for the resource group. For what this table's fields mean, see [Stack Resources Table](cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](cloud-canvas-ui-rm-project-stack.md) section.

### resource-template.json

For details about this node, see [Working with JSON Files](cloud-canvas-ui-rm-json-file-nodes.md).

### lambda-function-code

The **lambda-function-code** node together with its children maps to the `lambda-function-code` directory in your project. That `lambda-function-code` directory holds the code backing the AWS Lambda function resources your resource group defines. For more information, see [The lambda-function-code Directory](cloud-canvas-resource-definitions.md#cloud-canvas-lambda-function-code-subdirectory). See also the related notes for the [project-code ](#cloud-canvas-ui-rm-project-code) node.

### project-code

You'll find this node at the foot of the **Administration (advanced)** section within the resource manager navigation tree. The `project-code` directory holds the code backing the AWS Lambda function resources that **Cloud Canvas Resource Manager** itself uses. For more information, see [The project-code Directory](cloud-canvas-resource-definitions.md#cloud-canvas-project-code-subdirectory). The **project-code** node holds file and directory child nodes. Click a file node to view or edit its contents in the detail pane. For more information, see [Editing Resource Manager Files](cloud-canvas-ui-rm-text-editing.md).

## Importing Resource Definitions into Cloud Canvas

### Importing Resource Definitions into Cloud Canvas

The Cloud Canvas resource importer lets you pull definitions of existing AWS resources into a Cloud Canvas resource group. You can do this either through the Cloud Canvas Resource Manager inside Lumberyard Editor or from a command line prompt.

### Importing Resources using Lumberyard Editor

Within Lumberyard Editor, a resource can be imported either by supplying an [Amazon Resource Name (ARN)] or by picking one from a list.

**To import a resource by using an ARN**

1. From Lumberyard Editor's top menu, pick **AWS**, **Cloud Canvas**, **Resource Manager**.

1. Within the navigation pane, pick a resource group.

1. In the detail window, click **Import resource**, **Import using ARN**. Alternatively, right-click the resource in the navigation pane to open its context menu and pick **Import resource**, **Import using ARN**.

1. Inside the **Import using ARN** dialog box, supply both the ARN and the name of the resource you're about to import. Each one is mandatory.

Once you've entered both, the **Import** button switches on.

1.  **Import**.

**To import a resource by choosing from a list**

1. From Lumberyard Editor's top menu, pick **AWS**, **Cloud Canvas**, **Resource Manager**.

1. Within the navigation pane, pick a resource group.

1. In the detail window, pick **Import resource**, **Import using ARN**. Alternatively, right-click the resource in the navigation pane to open its context menu and pick **Import resource**, **Import using ARN**.

1. Inside the **Import from list** dialog box, set **Region** to the AWS Region holding the resource. It defaults to the project stack's region when one exists. As soon as you pick a region that holds importable resources, they begin populating the list.

1. The AWS service selector narrows the resources down by service, and the **Search** box then narrows them further by name.

1. Tick the check box at the left of every resource you wish to import.

1.  **Configure**.

1. Inside the **Configuration** dialog box, give each resource a reference name or keep the default. That default matches the resource's original AWS name.

1. To remove a selected resource from the list, right-click it to open its context menu and pick **Delete**.

1. Once you're set, click **Import**. A progress bar appears. Should anything go wrong, an **Import Error** message tells you about it.

1. Click **X** to dismiss the **Import from list dialog** box. The resources you brought in now appear in the Cloud Canvas Resource Manager details pane.

### Importing Resource Definitions Using the Command Line

To list and import resources from the Cloud Canvas command line, see [resource-importer list-importable-resources](cloud-canvas-command-line.md#cloud-canvas-command-line-resource-importer-list-importable-resources) and [resource-importer import-resource](cloud-canvas-command-line.md#cloud-canvas-command-line-resource-importer-import-resource).

### Understanding Resource Definitions

When you bring a resource in with the Cloud Canvas resource importer, keep in mind that what you're importing is the resource's definition, not the resource itself. Imagine, for example, that you use the AWS console to build a DynamoDB high score table named Table A. You write a game client that uploads scores and ship it to your players. Table A starts filling up with data from the people playing your game.

Later you decide to manage your resources and deployments through Cloud Canvas. Using the Cloud Canvas Resource Manager, you import Table A because its configuration values are exactly what you want and it has served your use cases well.

When you build a deployment around the imported resource, that deployment holds Table B, a brand-new table that copies Table A's structure but none of its data. Cloud Canvas manages Table B, which behaves just like Table A. Even so, Table B is not a pointer to Table A, and it carries neither Table A's data nor its history. Bear this distinction in mind whenever you import resource definitions.

### Automatically Imported Resource Definitions

Certain existing resources you pick may be tied to other resources. Lambda functions, for instance, can react to events from the triggers you select. Event notifications from an Amazon S3 bucket can drive alerts or kick off workflows. Cloud Canvas pulls in those related resources on your behalf automatically.

Cloud Canvas applies the following naming conventions to automatically imported resource definitions.

****

| Source | Naming Convention | Example Name of Imported Resource |
| --- | --- | --- |
| DynamoDB table, Lambda function, Amazon SNS topic, Amazon SQS queue | <resource_name> + "AutoAdded" + <resource_type> + <counter> | LambdaFunctionAutoAddedtable0 |
| Lambda function configuration resource?? | <lambda_function_name> + "Configuration" | LambdaFunctionConfiguration |
| Lambda function policy resource | <lambda_function_name> + "Permission" | LambdaFunctionPermission |
| DynamoDB table Lambda function event source | <DynamoDB_table_name> + "EventSource" | DynamoTableEventSource |

### Resources Supported for Import

The sections below enumerate, per supported AWS service, the resource attributes and related resources that Cloud Canvas brings in.

### Dynamo DB Tables

For DynamoDB tables, Cloud Canvas imports the following resource attributes:
+ `AttributeDefinitions`
+ `GlobalSecondaryIndexes`
+ `KeySchema`
+ `LocalSecondaryIndexes`
+ `ProvisionedThroughput`
+ `StreamSpecification`

### Amazon S3 Buckets

For Amazon S3 buckets, Cloud Canvas imports the following resource attributes:
+ `CorsConfiguration`
+ `LifecycleConfiguration`
+ `NotificationConfiguration`
+ `Tags`
+ `VersioningConfiguration`
+ `WebsiteConfiguration`

For Amazon S3 buckets, Cloud Canvas also imports the following related resources:
+ Lambda functions
+ Amazon SQS queues
+ Amazon SNS topics

### Lambda Functions

For Lambda functions, Cloud Canvas imports the following resource attributes:
+ `Code`
+ `Description`
+ `Handler`
+ `MemorySize`
+ `Role`
+ `Runtime`
+ `Timeout`
+ `VpcConfig`

For Lambda functions, Cloud Canvas also imports the following related resources:
+ Lambda function configurations
+ Lambda function permissions
+ DynamoDB tables
+ Event source mappings

### Amazon SNS Topics

For Amazon SNS topics, Cloud Canvas imports the following resource attributes:
+ `DisplayName`
+ `Subscription`

For Amazon SNS topics, Cloud Canvas also imports any Lambda functions that are related resources.

### SQS Queues

For SQS queues, Cloud Canvas imports the following resource attributes:
+ `DelaySeconds`
+ `MaximumMessageSize`
+ `MessageRetentionPeriod`
+ `ReceiveMessageWaitTimeSeconds`
+ `RedrivePolicy`
+ `VisibilityTimeout`

## Understanding Resource Status Descriptions

### Understanding Resource Status Descriptions

The **Cloud Canvas Resource Manager** surfaces the status of AWS resources in spots like the progress log. The list below explains the resource status codes you'll commonly see. To learn why a resource currently sits at a given status, hover your mouse over the status text in the resource manager.

**Create in progress** – AWS is currently building the resource.

**Create complete** – The resource was built successfully in AWS.

**Create failed** – AWS was unable to build the resource.

**Update in progress** – AWS is currently updating the resource.

**Update complete** – The resource was updated successfully in AWS.

**Update failed** – AWS was unable to update the resource.

**Delete in progress** – AWS is currently removing the resource.

**Delete complete** – The resource has been removed from AWS.

**Rollback in progress** – Something failed, and AWS CloudFormation is trying to return the resource to the state it was in before.

**Rollback failed** – A rollback didn't succeed. AWS resources sitting at this status inside a CloudFormation stack are left in an inconsistent state. You might need to delete the stack and recreate it.

## Editing Resource Manager Files

### Editing Resource Manager Files

Within the **Cloud Canvas Resource Manager** dialog, the navigation pane holds several nodes standing in for text files kept on disk. One such example is the [resource-template.json ](cloud-canvas-ui-rm-json-file-nodes.md#cloud-canvas-ui-rm-resource-template-json) node.

A template file's child nodes each correspond to one section of that parent template file. These children make it easier to find and edit the resource definition sections inside the parent template file.

### Using the Internal Editor

Pick a text file node in the navigation pane and its contents, along with the text editing controls, appear in the **Cloud Canvas Resource Manager** detail pane. The detail pane lets you read and edit what's in the file. The **Edit**, **Search** menu item finds text, while the **Previous** and **Next** buttons step you between matches. Once you've edited a file, save it by clicking **Save** in the toolbar or by choosing **File**, **Save**.

**Note**
Whatever you change inside a template file's child nodes always gets written back to the parent node template file.

### Using an External Editor

Rather than editing files in the **Cloud Canvas Resource Manager**, you can hand the job to an external script editor. Which editor that is gets set in Lumberyard Editor.

**To specify an external script editor**
+ In Lumberyard Editor, click **File**, **Global Preferences**, **Editor Settings**, **General Settings**, **Files**, **External Editors**, **Scripts Editor**.

**To open a file in an external script editor**
+ Right-click the file in the navigation pane and choose **Open in script editor**:

To put the template file's path on the clipboard, right-click the file in the navigation pane and choose **Copy path to clipboard**.

### Notes

Note the following:
+ Opening a template file's child node in a script editor actually opens the whole (parent) file for editing.
+  When your project files sit under source control, Lumberyard asks you to check them out before they can be edited. The source control icon in the toolbar updates on the fly to reflect the source-control status of whichever file is selected.
+  Should a file's on-disk contents change while you still have unsaved edits in the editor, Lumberyard asks whether to pull the updated contents from disk and overwrite the modified contents in the editor.

## Making a Cloud Canvas Deployment Active

### Making a Cloud Canvas Deployment Active

You get to pick which deployment Lumberyard Editor treats as active. The active deployment is the one you're working with inside Lumberyard Editor, and its resources are what Lumberyard Editor draws on when you launch your game. Selecting the [Working with Resource Groups](cloud-canvas-ui-rm-resource-groups.md) node or a [Managing Individual Resource Groups](cloud-canvas-ui-rm-resource-groups.md#cloud-canvas-ui-rm-individual-resource-group) node in the **Cloud Canvas ****Resource Manager** navigation pane shows status information tied to the active deployment.

You can also choose which deployment all team members treat as active by default.

**Note**
Before you can pick a deployment, you must have initialized **Cloud Canvas ****Resource Manager** to work with your AWS account and have created a deployment. For more information, see [Initializing Cloud Canvas Resource Manager](cloud-canvas-ui-rm-initialize.md) and [Create Deployment ](cloud-canvas-ui-rm-deployments.md#cloud-canvas-ui-rm-create-deployment).

### Making a Deployment Active

There are several routes to making a deployment active in **Cloud Canvas Resource Manager**.

**To make a deployment active**
+ To make a deployment active, do one of the following:
  +  In Lumberyard Editor, click **AWS**, **Cloud Canvas**, **Select a deployment**.
  +  On the **Cloud Canvas Resource Manager** toolbar, click the current deployment's name, or click **(none)** when none is set:

When the prompt appears, pick the deployment you want active:

One or more deployments might carry a **protected** marking. For more information, see [Using Protected Deployments ](cloud-canvas-protected-deployments.md).
  + In the **Cloud Canvas Resource Manager** navigation pane, right-click the deployment you want active, then click **Make active deployment**:

### Making a Deployment the Default

The **Cloud Canvas Resource Manager** also lets you set a deployment as the default.

**To make a deployment active by default for all team members**

1.  In Lumberyard Editor, click **AWS**, **Cloud Canvas**, **Cloud Canvas Resource Manager**.

1.  Within the **Cloud Canvas configuration** navigation tree, expand **Administration (advanced)**, and then expand **Deployments**.

1. Right-click the deployment you want as the default, then click **Make default deployment**:

**To use the command line to make a deployment the default**
+ To set the default deployment from the command line, run the following command:

```
  lmbr_aws deployment default --set <deployment name>
  ```

## Troubleshooting

### Troubleshooting

| --- |
| This feature is in [preview] release and is subject to change.  |

Consult the following if you run into problems while using the Project Configurator.

**Perforce integration**
With Perforce integration switched on for the tooling, the Project Configurator checks out the files below from Perforce on its own. Without it, clear the read-only flag by hand:
+ `project_asset_folder\gems.json`
+ `project_asset_folder\game.cfg`
+ `lumberyard_version\bootstrap.cfg`
+ `lumberyard_version\dev\game_project_folder\project.json`

**Cannot create a new project**
Confirm that the `lumberyard_version\dev\game_project_folder\project.json` file can be written to.

Check that the name you entered is valid and free of special characters or whitespace.

**Cannot enable or disable a gem**
Confirm the `project_asset_folder\gems.json` file is writable before you try to save gem enable/disable changes.

**New project or gem does not appear in Visual Studio**
Confirm you've run `lmbr_waf configure` from a command line, which rebuilds the Visual Studio solution to take in the new project or gem.

Should the project or gem still be missing from Visual Studio, verify that the `enabled_game_projects` field in the `lumberyard_version\dev\_WAF_\user_settings.options` file names your project.

**Wrong project gets loaded in Lumberyard Editor**
Confirm that `lumberyard_version\dev\bootstrap.cfg` is writable. Then open the Project Configurator, pick the project to open, and choose **Set as default**.

Also verify that the `sys_game_folder` field in the `lumberyard_version\dev\bootstrap.cfg` file names your project.
