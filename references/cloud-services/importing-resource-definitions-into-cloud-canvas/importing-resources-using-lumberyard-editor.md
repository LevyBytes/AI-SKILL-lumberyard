# Importing Resource Definitions into Cloud Canvas

<a id="source-importing-resource-definitions-into-cloud-canvas"></a> <a id="source-importing-resource-definitions-into-cloud-canvas-1"></a> <a id="source-importing-resources-using-lumberyard-editor"></a> <a id="source-importing-resource-definitions-using-the-command-line"></a> <a id="source-understanding-resource-definitions"></a> <a id="source-automatically-imported-resource-definitions"></a> <a id="source-resources-supported-for-import"></a>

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

To list and import resources from the Cloud Canvas command line, see [resource-importer list-importable-resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-resource-importer-list-importable-resources) and [resource-importer import-resource](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-resource-importer-import-resource).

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
| DynamoDB table, Lambda function, Amazon SNS topic, Amazon SQS queue | <resource_name> + "AutoAdded" + <resource_type> + &lt;counter&gt; | LambdaFunctionAutoAddedtable0 |
| Lambda function configuration resource?? | <lambda_function_name> + "Configuration" | LambdaFunctionConfiguration |
| Lambda function policy resource | <lambda_function_name> + "Permission" | LambdaFunctionPermission |
| DynamoDB table Lambda function event source | <DynamoDB_table_name> + "EventSource" | DynamoTableEventSource |

### Resources Supported for Import

The sections below enumerate, per supported AWS service, the resource attributes and related resources that Cloud Canvas brings in.
