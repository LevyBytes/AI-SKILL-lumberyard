# Making a Cloud Canvas Deployment Active: Making a Cloud Canvas Deployment Active, Making a Deployment Active, Making a Deployment the Default

<a id="source-making-a-cloud-canvas-deployment-active"></a> <a id="source-making-a-cloud-canvas-deployment-active-1"></a> <a id="source-making-a-deployment-active"></a> <a id="source-making-a-deployment-the-default"></a>

You get to pick which deployment Lumberyard Editor treats as active. The active deployment is the one you're working with inside Lumberyard Editor, and its resources are what Lumberyard Editor draws on when you launch your game. Selecting the [Working with Resource Groups](working-with-resource-groups/managing-resource-groups.md) node or a [Managing Individual Resource Groups](working-with-resource-groups/managing-resource-groups.md) node in the **Cloud Canvas ****Resource Manager** navigation pane shows status information tied to the active deployment.

You can also choose which deployment all team members treat as active by default.

**Note**
Before you can pick a deployment, you must have initialized **Cloud Canvas ****Resource Manager** to work with your AWS account and have created a deployment. For more information, see [Initializing Cloud Canvas Resource Manager](initializing-cloud-canvas-resource-manager.md) and [Create Deployment ](working-with-deployments.md).

### Making a Deployment Active

There are several routes to making a deployment active in **Cloud Canvas Resource Manager**.

**To make a deployment active**
+ To make a deployment active, do one of the following:
  +  In Lumberyard Editor, click **AWS**, **Cloud Canvas**, **Select a deployment**.
  +  On the **Cloud Canvas Resource Manager** toolbar, click the current deployment's name, or click **(none)** when none is set:

When the prompt appears, pick the deployment you want active:

One or more deployments might carry a **protected** marking. For more information, see [Using Protected Deployments ](using-protected-deployments.md).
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
