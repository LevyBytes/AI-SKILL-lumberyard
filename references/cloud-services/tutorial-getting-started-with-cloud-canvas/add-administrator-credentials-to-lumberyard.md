# Tutorial

<a id="source-step-4-add-administrator-credentials-to-lumberyard"></a> <a id="source-step-5-upload-resources-to-aws-and-create-a-deployment"></a> <a id="source-step-6-learn-more"></a>

To start managing a Cloud Canvas project, take the IAM user credentials you generated earlier and load them into a profile that Cloud Canvas can reach easily. You can do this through either Lumberyard Editor or a command line prompt.

**To enter your credentials in Lumberyard Editor**

1. Launch Lumberyard Editor by any one of these methods:
   + From the desktop, double-click the Lumberyard Editor icon. [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)
   + From Lumberyard Setup Assistant, on the **Summary** page, click **Launch Editor**.
   + For Visual Studio 2017, navigate to the `lumberyard-version\dev\Bin64vc141` directory and double-click `Editor.exe`.

1.  From Lumberyard Editor, choose **AWS**, **Credentials manager**.
Illustration: Open Credentials manager ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

1. In the **Credentials Manager** dialog, click **Add profile**.
Illustration: Click Add profile ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

1. In the **Add profile** dialog box, enter the following information:
   + For **Profile name**, enter a name of your choice (for example, **CloudCanvasAdmin**).
   + For **AWS access key** and **AWS secret key**, enter the access key and secret key.

Illustration: Enter profile information for your AWS account in Lumberyard Editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).
**Important**
Never pass these credentials along to anyone or commit them to source control. Whoever holds them effectively owns your AWS account, and a bad actor could rack up charges on it.

1. Click **Save**.

1. In **Credentials Manager**, click **OK**.
Illustration: Profile added in the Credentials Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

You've now built a profile for administering a Cloud Canvas project. That profile name is bound to your credentials and stored locally on your machine in your AWS credentials file, which normally sits in your `C:\Users\user_name\.aws\` directory. Conveniently, other tools, among them the [AWS Command Line Interface] and the [AWS Toolkit for Visual Studio], can read these same credentials.

### Step 5: Upload Resources to AWS and Create a Deployment

You're now set to have the resources your project defines created in AWS.

There are two parts to this:

1. Standing up a project stack in AWS to hold whatever resources your cloud gems call for.

1. Standing up a deployment. Think of a deployment as its own self-standing copy of your project's AWS resources earmarked for one purpose, say development, testing, or production.

**To upload resources to AWS**

1.  From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Resource Manager**.

1. In **Resource Manager**, click **Upload all resources**.
Illustration: Upload all resources in AWS. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

1. In the **Initialize Resource Manager** dialog box, click **Yes**.
Illustration: Initialize Resource Manager ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

1. In the **Initialize Cloud Canvas Resource Manager** dialog box, review the fields provided.
Illustration: Provide a project stack name, AWS profile, and AWS region ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).
   + **Project stack name** – This name defaults to the name of your project. You can provide a different name if you want.
   + **AWS profile** – This is the profile that you prepared in the previous procedure. You can click **Edit** to edit this profile or **Add profile** to add another profile.
   + **AWS region** – This defaults to **us-east-1**, which supports all Lumberyard cloud gems. Not all cloud gems are supported in all AWS regions.

1. Click **Create**. The **Progress log** indicates **Operation in progress**. Creating the project stack in AWS takes about 5 to 10 minutes.
Illustration: Project stack creation in progress ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

1. In the **Create deployment** dialog box, enter a name for your deployment (for example, **dev**, **test**, or **prod**).
Illustration: Enter a deployment name ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md)).

1. Click **Create**. The deployment operation takes about 10 minutes.

### Step 6: Learn More

Have a look at the following resources.

****

| Task | Topic |
| --- | --- |
| Learn more about each of the cloud gems (including cloud gems not in the CloudGemSamples project) | [Cloud Gems](../framework/cloud-gems.md) |
| Add additional gems and cloud gems to a project | [Enabling Gems](../../gems/enabling-gems.md) |
| Use the AWS Management Console to see your resources in AWS | [Inspect Your Resources in AWS](../inspect-your-resources-in-aws.md) |
| Create security groups for Cloud Canvas team management | [Create IAM Users and Groups to Administer Cloud Canvas Teams](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial-team-admin.md) |
| Create your own cloud gems | [Creating a Cloud Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-getting-started-create-gem.md) |
| Remove the resources that you created in AWS | [Delete Your Cloud Canvas Deployments and Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-how-to-delete-deployments.md) |


Prerequisites: [owning command, object or section context](prerequisites.md).
