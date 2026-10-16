# Tutorial

<a id="source-tutorial-getting-started-with-cloud-canvas-inspect-your-resources-in-aws-managing-cloud-canvas-profiles-cloud-canvas-tools-in-lumberyard-editor-"></a> <a id="source-overview"></a> <a id="source-tutorial-getting-started-with-cloud-canvas"></a> <a id="source-tutorial-getting-started-with-cloud-canvas-1"></a> <a id="source-prerequisites"></a> <a id="source-step-1-sign-up-for-aws"></a> <a id="source-step-2-create-an-iam-user-to-administer-the-cloud-canvas-project"></a>

Through cloud gems, Cloud Canvas links Lumberyard to Amazon Web Services (AWS) to switch on connected features in your game. In this tutorial you'll push the resources for a cloud-gem-enabled project up to AWS, walking through each of these tasks:
+ Signing up for an AWS account.
+ Creating an AWS Identity and Access Management (IAM) user to administer your Cloud Canvas project.
+ Enabling cloud gems in your project.
+ Adding your IAM administrative credentials to Lumberyard.
+ Uploading resources to AWS and creating a deployment.

If you like, you can go further and learn to examine your resources in AWS, set up IAM users and groups for administration, and tear Cloud Canvas deployments and resources back out of AWS.

### Prerequisites

Take care of the following before you begin this tutorial:
+ [Install and set up](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/setting-up-intro.md) Lumberyard.
+ Read [Implementing Connected Features with Cloud Canvas](../implementing-connected-features-with-cloud-canvas.md).

### Step 1: Sign up for AWS

Signing up for AWS opens the door to every one of its cloud capabilities. To surface those services inside Lumberyard, Cloud Canvas builds resources within your AWS account, and you pay only for whatever services you actually consume. New AWS customers can begin with Cloud Canvas at no charge; for more information, see [AWS Free Tier].

Already have an AWS account, whether yours or your team's? Jump ahead to Step 2.

Without an AWS account, run through the steps below to make one.

**To sign up for an AWS account**

1. Open the AWS account sign-up page.

1. Follow the online instructions.

One part of signing up has you take a phone call and key a verification code into the phone's keypad.

**Note**
Creating the account requires you to supply a payment method. Even though the tutorials here stay inside the [AWS Free Tier], keep in mind that charges are still possible.
Jot down your AWS account number, since the next step uses it.

### Step 2: Create an IAM User to Administer the Cloud Canvas Project

With your AWS account in place, you now need an IAM user holding the right permissions to administer a Cloud Canvas project. Access to your AWS account is governed through IAM.

AWS makes you present credentials to prove you hold the right permissions for whatever AWS services you reach. You'll feed those credentials into Lumberyard Editor while setting up your project.

The IAM user you make will sit in a group that carries administrator permissions, which lets the group's members build the Cloud Canvas resources and surface them through Lumberyard. Members of this group get special permissions reaching well past those of an ordinary Cloud Canvas user.

Working on a team, you, as a member of the administrators' group, can mint an IAM user for everyone on your team. IAM lets you tailor permissions to each person's part in the project. You might, say, allow only designers to edit a database, or keep team members from accidentally writing to resources your players touch.

For more information on IAM and permissions, see the [IAM User Guide].
