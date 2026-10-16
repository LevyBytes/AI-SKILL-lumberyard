# Freeing Up AWS Resources: Prerequisites

<a id="source-prerequisites"></a>

To put the cleanup tool to work, you have to take care of the following:
+ Have access to a Windows computer.
+ Install Lumberyard on your computer.
+ Set up and configure an AWS admininstrator IAM profile and set an admininstrator profile name as default on your computer.

For more information, see [Step 2: Create an IAM User to Administer the Cloud Canvas Project](../tutorial-getting-started-with-cloud-canvas/prerequisites.md) and [Step 4: Add Administrator Credentials to Lumberyard](../tutorial-getting-started-with-cloud-canvas/add-administrator-credentials-to-lumberyard.md) in the [Cloud Canvas tutorial](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md).
+ Install the [AWS CLI], [configure] it with an admininstrator IAM profile, and set it to your preferred region.

For steps on installing the AWS CLI on Windows, see [Installing the AWS Command Line Interface]. The AWS CLI needs Python. You're welcome to use the Python that ships with Lumberyard, as long as it's reachable on your system's `PATH`.
+ Use Cloud Canvas Resource Manager or the `lmbr_aws` tool to create a Cloud Canvas project stack.
**Note**
On a fresh Lumberyard installation where you need to clear out resources before a project stack can be created, run through the steps below.
In Project Configurator, set the default project to one that has the Cloud Canvas Common gem turned on.
Work out the name of the AWS profile you intend to use. To find existing profiles, look through either the `credentials` or `config` file inside the `%SystemDrive%\Users\user_name\.aws\` directory.
Enter the following command to configure the AWS CLI to use the profile.

```
     aws configure --profile profile_name
```

From the `lumberyard_installation\dev` directory, run the following command.

```
     lmbr_aws profile default --set profile_name
```

That drops the profile into the `DefaultProfile` section of the [user-settings.json](../working-with-json-files.md) file. From Lumberyard version 1.15 on, the Cloud Canvas cleanup tool insists that a default profile be set in the `user-settings.json` file.
The example command below sets the default Cloud Canvas profile to `CloudCanvasAdmin` for the CloudGemDefectReportSample project at the Lumberyard installation location `C:\Lumberyard\`.

```
     C:\Lumberyard\dev>lmbr_aws profile default --set CloudCanvasAdmin
```

That command turns out the following output.

```
     [WAF] Engine Root: C:\Lumberyard\dev\
     Saving C:\Lumberyard\dev\Cache\CloudGemDefectReportSample\pc\User\AWS\user-settings.json
     
     Default Profile: CloudCanvasAdmin
```



Prerequisites: [owning command, object or section context](the-cloud-canvas-cleanup-tool.md).
