# Working with Project Stacks: Working with Project Stacks, Project Stack Status Table, Upload Resources, Stack Resources Table

<a id="source-working-with-project-stacks"></a> <a id="source-working-with-project-stacks-1"></a> <a id="source-project-stack-status-table"></a> <a id="source-upload-resources"></a> <a id="source-stack-resources-table"></a>

Selecting the **Project stack** node in the **Cloud Canvas Resource Manager** navigation pane causes the detail pane to display details about the AWS CloudFormation stack currently in use by Cloud Canvas.

Note the following:
+ Selecting a project stack node with no AWS profile set up causes Lumberyard to ask you to supply one. Without a profile, Lumberyard cannot report the status of your project's resources. For more information, see [Managing Cloud Canvas Profiles](managing-cloud-canvas-profiles.md).
+ Selecting the **Project stack** node before the project has been initialized for Cloud Canvas causes Lumberyard to ask you to initialize the project and build a project stack. For more information, see [Initializing Cloud Canvas Resource Manager](initializing-cloud-canvas-resource-manager.md).

### Project Stack Status Table

The **Project stack status** table reports the condition of the AWS CloudFormation stack that holds the resources your project's resource groups use.

This table has the following columns:

**Pending** – Flags cases where the local stack templates or code have been edited but not yet pushed to AWS. Hovering your mouse pointer over a value in this column reveals why the change is still pending. Following are the possible values:
+ **Create** – The stack is defined locally but has not been created in AWS.
+ **Update** – The stack's template and/or Lambda function code has been changed locally but not yet uploaded to AWS.
+ **Delete** – The stack has been removed from the local definitions but has not been deleted in AWS. If you are using a source control system, this status can indicate that a new stack has been added to the project. However, your local copy of the source control is out of date and doesn't contain the definition for the new stack.
+  **--** – No change is pending.

**Status** – The condition of the AWS CloudFormation stack. See [Understanding Resource Status Descriptions](understanding-resource-status-descriptions.md) for what the values in this column mean. For extra status detail, rest your pointer on the status indicator.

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

**Status** – The resource's present condition. For what the possible status values mean, see [Understanding Resource Status Descriptions](understanding-resource-status-descriptions.md). For extra status detail, rest your pointer on the status.

**Timestamp** – When the most recent change happened.

**ID** - A shortened form of the stack's AWS ID. Rest your pointer on the truncated ID to view it in full.
