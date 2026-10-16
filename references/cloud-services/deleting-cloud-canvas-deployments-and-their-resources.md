# Deleting Cloud Canvas Deployments and Their Resources: Deleting Cloud Canvas Deployments and Their Resources

<a id="source-deleting-cloud-canvas-deployments-and-their-resources"></a> <a id="source-deleting-cloud-canvas-deployments-and-their-resources-1"></a>

To strip Cloud Canvas functionality from your Lumberyard project, along with the AWS resources behind it, reach for either **Cloud Canvas Resource Manager** or the Cloud Canvas command line.

**Warning**
Leave these actions to administrators only. Removing every AWS resource that Cloud Canvas manages for your Lumberyard project cuts off your players from all of the Cloud Canvas resource groups that drive your game's cloud-connected features.

**To use Cloud Canvas Resource Manager to delete Cloud Canvas deployments and their resources**

1. When Lumberyard is under source control, confirm that the `<root>\<game>\AWS\project-settings.json` file is checked out and writeable.

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Cloud Canvas Resource Manager**.

1. Within the **Cloud Canvas configuration** navigation pane, expand **Administration (advanced)** and then **Deployments**. The project's deployments are then listed.

1. Pick the deployment you want gone and click **Delete deployment**.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-how-to-delete-deployments.md)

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
