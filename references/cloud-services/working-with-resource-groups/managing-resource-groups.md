# Working with Resource Groups

<a id="source-working-with-resource-groups-importing-resource-definitions-into-cloud-canvas-understanding-resource-status-descriptions-editing-resource-manager-files-"></a> <a id="source-overview"></a> <a id="source-working-with-resource-groups"></a> <a id="source-working-with-resource-groups-1"></a> <a id="source-managing-resource-groups"></a> <a id="source-managing-individual-resource-groups"></a> <a id="source-adding-resources-to-a-new-resource-group"></a> <a id="source-importing-resources"></a> <a id="source-creating-resources-in-aws"></a>

Resource groups specify the AWS resources needed by cloud-connected game features like high score tables. You define each resource group on your local machine and then upload it to AWS, where the features you named are provisioned in the cloud.

The **Cloud Canvas Resource Manager** lets you handle resource groups all together or one at a time. You can build a resource group locally, list the AWS resources you want it to include, and then upload that definition so it's created in AWS. This document walks you through using **Cloud Canvas Resource Manager** for these and other resource-group tasks.

### Managing Resource Groups

To review the status of the resource groups in your project's current deployment, click **Resource Groups** in the **Cloud Canvas configuration** navigation pane. Note the following:
+ Selecting **Resource Groups** with no AWS profile set up causes Lumberyard to ask you to supply one. Without a profile, Lumberyard cannot report the status of your project's resources. For more information, see [Managing Cloud Canvas Profiles](../managing-cloud-canvas-profiles.md).
+ Selecting **Resource Groups** when deployments exist but none is active causes Lumberyard to ask you to pick one. For more information, see [Making a Cloud Canvas Deployment Active](../making-a-cloud-canvas-deployment-active.md).

The **Resource Groups **detail pane lists the resource groups in your current deployment:

The **Resource Groups** detail pane has the following options:

**Upload all resources**
Kicks off the process of adjusting your AWS resources as needed so they match every definition across all your local resource groups. As the update runs, resource groups whose **Pending** status reads **Create** shift to a **Status** of **Create complete**. The update might take a few minutes.

Note the following:
+ If you haven't yet paired your Lumberyard project with an AWS account for the resources you intend to upload, Lumberyard asks you to do so. Preparing your Lumberyard project for AWS requires that you be an administrator of the AWS account you use. For more information, see [Initializing Cloud Canvas Resource Manager](../initializing-cloud-canvas-resource-manager.md).
+ Once the project is initialized, Lumberyard asks you to create a deployment for it. A deployment builds all the AWS resources named in your resource group definition.

For more information, see [Create Deployment ](../working-with-deployments.md).

**Add resource group**
Adds a fresh resource group definition to your Lumberyard project. A resource group definition stands for one game feature, such as a high score system. The definition lists the AWS resources that feature will draw on.
Clicking **Add resource group** opens the **New resource group** dialog:

Provide the following information:
+  **Resource group name** – The resource group's name, which must be alphanumeric. Lumberyard uses this name to create an AWS CloudFormation stack resource definition in the [deployment-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-template) file.
+  **Example resources** – (Optional) Decide whether to bundle example resources into the resource group. The examples let you see how resources get defined in a group, or you can adapt them into a working feature for your project.

**Resource group status**
Reports the AWS CloudFormation stack status for each resource group in the active deployment. **Resource group** shows the resource group name. For what the rest of this table's fields mean, see [Stack Resources Table](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](../working-with-project-stacks.md) section.

**Progress log**
Reports the progress of AWS CloudFormation stack updates. For more information, see [Viewing the Cloud Canvas Progress Log](../viewing-the-cloud-canvas-progress-log.md).

### Managing Individual Resource Groups

Every child node beneath **Resource Groups** stands for one resource group in your Lumberyard project. Select any of them and the detail pane displays that resource group's status.

### Adding Resources to a New Resource Group

A freshly created resource group has no AWS resource definitions in it yet. Use the **Add resource** option to add one:

#### Importing Resources

You can also click **Import resource** to bring in an AWS resource that already lives in your AWS account. For more information, see [ Importing Resource Definitions into Cloud Canvas](../importing-resource-definitions-into-cloud-canvas/importing-resources-using-lumberyard-editor.md).

#### Creating Resources in AWS

The resource definitions you add exist only locally and merely describe the AWS resources you intend to use. The resources themselves stay uncreated in AWS until you click **Create resources**:
