# Working with Deployments

<a id="source-working-with-deployments"></a> <a id="source-working-with-deployments-1"></a> <a id="source-create-deployment"></a> <a id="source-deployment-status-table"></a> <a id="source-individual-deployment-nodes"></a> <a id="source-individual-deployment-status-table"></a> <a id="source-upload-all-resources"></a> <a id="source-delete-deployment"></a> <a id="source-stack-resources-table"></a>

**Topics**
+ [Create Deployment](working-with-deployments.md)
+ [Deployment Status Table](working-with-deployments.md)
+ [Individual Deployment Nodes](working-with-deployments.md)
+ [Making a Cloud Canvas Deployment Active](making-a-cloud-canvas-deployment-active.md)
+ [Testing Different Mappings](testing-different-mappings.md)
+ [Using Protected Deployments](using-protected-deployments.md)
+ [Deleting Cloud Canvas Deployments and Their Resources](deleting-cloud-canvas-deployments-and-their-resources.md)

Think of a deployment as a self-contained copy of the AWS resources your game draws on. They come in handy for keeping game lifecycle phases, development, test, production, cleanly apart. Over in the resource manager navigation pane, the **Deployments** node reports where each of your project's deployments stands, and it's also where you go to spin up a new one.

Illustration: Deployments ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md)).

**Note**: Select the **Deployments** node while no AWS profile is set up and Lumberyard will ask you for one. Without a profile, the status of the project's deployments can't be shown. For more information, see [Managing Cloud Canvas Profiles](managing-cloud-canvas-profiles.md).

### Create Deployment

Click **Create deployment** to start the creation of a deployment:

Illustration: Create deployment ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md)).

The first time you upload resources, the dialog may instead look like this:

Illustration: Create deployment message ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md)).

Supply a value for **Deployment name**. Lumberyard tacks that name onto the project stack name to form an AWS CloudFormation stack for the deployment.

Click **OK** to launch the deployment creation. A node for the deployment then turns up under **Deployments** in the resource manager navigation pane, while over in the detail pane the [Viewing the Cloud Canvas Progress Log](viewing-the-cloud-canvas-progress-log.md) lays out how the creation is going.

### Deployment Status Table

For each deployment, the **Deployment status** table reports the state of its AWS CloudFormation stack, with **Deployment** giving the deployment name. The other fields in the table are described under [Stack Resources Table](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](working-with-project-stacks.md) section.

### Individual Deployment Nodes

Each child node beneath the **Deployment** node stands for one of the Lumberyard project's deployments. Selecting a **Deployment** node makes the detail pane display that deployment's current status.

Illustration: Deployment detail pane ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md)).

**Note**
Select a **Deployment** node while no AWS profile is set up and Lumberyard will ask you for one. Without a profile, the status of the project's deployments can't be shown. For more information, see [Managing Cloud Canvas Profiles](managing-cloud-canvas-profiles.md).

### Individual Deployment Status Table

The state of the AWS CloudFormation stack for the chosen deployment is reported by the **&lt;Deployment Name&gt; deployment status** table. What that table contains is described under [Project Stack Status Table](working-with-project-stacks.md) in the [Working with Project Stacks ](working-with-project-stacks.md) section.

### Upload All Resources

Click **Upload all resources** to kick off modifying, creating, or deleting resources in the current AWS deployment so they line up with your local definitions for every resource group.

### Delete Deployment

Click **Delete deployment** to begin tearing the deployment's resources out of AWS. Doing so removes the resources defined by all resource groups.

Illustration: Delete deployment ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md)).

For more information about deleting deployments, see [Deleting Cloud Canvas Deployments and Their Resources](deleting-cloud-canvas-deployments-and-their-resources.md).

### Stack Resources Table

For the chosen deployment, the **Stack resources** table reports the state of every resource defined across all its resource groups. The fields in that table are described under [Stack Resources Table](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](working-with-project-stacks.md) section.
