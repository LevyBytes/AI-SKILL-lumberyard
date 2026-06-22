# Tutorial Getting Started With Cloud Canvas, Inspect Your Resources In Aws, Managing Cloud Canvas Profiles, Cloud Canvas Tools In Lumberyard Editor ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Tutorial: Getting Started with Cloud Canvas; Inspect Your Resources in AWS; Managing Cloud Canvas Profiles; Cloud Canvas Tools in Lumberyard Editor; Working with Deployments.

## Tutorial: Getting Started with Cloud Canvas

### Tutorial: Getting Started with Cloud Canvas

Through cloud gems, Cloud Canvas links Lumberyard to Amazon Web Services (AWS) to switch on connected features in your game. In this tutorial you'll push the resources for a cloud-gem-enabled project up to AWS, walking through each of these tasks:
+ Signing up for an AWS account.
+ Creating an AWS Identity and Access Management (IAM) user to administer your Cloud Canvas project.
+ Enabling cloud gems in your project.
+ Adding your IAM administrative credentials to Lumberyard.
+ Uploading resources to AWS and creating a deployment.

If you like, you can go further and learn to examine your resources in AWS, set up IAM users and groups for administration, and tear Cloud Canvas deployments and resources back out of AWS.

### Prerequisites

Take care of the following before you begin this tutorial:
+ [Install and set up](setting-up-intro.md) Lumberyard.
+ Read [Implementing Connected Features with Cloud Canvas](cloud-canvas-intro.md).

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

### Create an IAM User and an Administrator Group

This part takes you through IAM best practices by setting up an IAM user plus an administrator group in your account for that user to belong to.

**To create an IAM user and group in your account**

1. Sign in to the AWS Management Console and open the IAM console.

1. In the navigation pane, click **Users**.

1. Click **Add user**.

1. For **User name**, enter a user name like *CloudCanvasAdmin*. Permitted characters are letters, digits, plus (+), equal (=), comma (,), period (.), at (@), underscore (-), and hyphen (-). Casing doesn't matter, and the name can run up to 64 characters.

1. Select the check box next to **Programmatic access**.

1. Select the check box next to **AWS Management Console access**, select **Custom password**, and then enter a new password in the text box.
**Note**
Setting up a user for someone else, you can tick **Require password reset** so that person has to choose a new password the first time they sign in.

1. Click **Next: Permissions**.

1. Click **Create group**.

1. In the **Create group** dialog box, enter a name like *CloudCanvasAdministrators* for the group. Permitted characters are letters, digits, plus (+), equal (=), comma (,), period (.), at (@), underscore (-), and hyphen (-). Casing doesn't matter, and the name can run up to 128 characters.

1. In the **Policy name** list, select the check box next to **AdministratorAccess**. That policy carries the permissions required to build and run a Cloud Canvas project.
**Warning**
Granting nearly every permission in the AWS account, the **AdministratorAccess** policy belongs only on the account's administrator. Otherwise, other team members can take actions that rack up unwanted charges in your AWS account.

1. Click **Create group**.

1. In the list of groups, select the check box for your new group if it is not already selected. If necessary, click **Refresh** to see the group in the list.

1. Click **Next: Review** to review your choices.

1. When you are ready to proceed, click **Create user**.

Along with your IAM user, two crucial credentials are generated: an access key and a secret access key. You'll later type these into Lumberyard Editor to get at the AWS resources in your project.

1. Click **Show** to view your secret access key and password, or click **Download .csv** to download the credentials in a `.csv` file. Your credentials will look something like this:
   + Access key ID: AKIAIOSFODNN7EXAMPLE
   + Secret access key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

There's also a **Send email** button that mails you the sign-in instructions. Beyond this point, the AWS Management Console won't show you the secret access key again.
**Important**
Guard your AWS account by keeping the keys confidential, and never put them in email. Don't pass them outside your organization, even when a request looks like it's from AWS or Amazon.com. No legitimate Amazon representative will ever ask you for your secret key.

1. At this point you've made an IAM user named *CloudCanvasAdmin* together with a *CloudCanvasAdministrators* administrator group that holds it. Want to verify that? Click **Groups** in the navigation pane, then under **Group Name** click *CloudCanvasAdministrators*; the *CloudCanvasAdmin* user shows up in that group's user list.

**Note**
This tutorial puts just one IAM user in the administrator group, though you can add more whenever you need to.

Lose your secret access key and you'll have to generate a brand-new set of keys.

**To create a new set of keys**

1. Open the IAM console.

1. In the left navigation pane, click **Users**.

1. In the **User name** list, click the user name for which you want to generate new access keys.

1. On the **Summary** page, click the **Security credentials** tab.

1. In the **Access keys** section, click **Create access key**.

### Step 3: Enable One or More Cloud Gems in Your Project

What switches Cloud Canvas functionality on in Lumberyard is [gems](gems-system-gems.md) and [cloud gems](cloud-canvas-cloud-gems-intro.md). A gem is an extension that lets Lumberyard projects share code and assets, and a cloud gem is a gem that taps AWS to deliver connected features. The [Project Configurator](configurator-intro.md) is the tool you use to turn gems and cloud gems on in your project.

For this tutorial you'll work with the Lumberyard CloudGemSamples project, which bundles in many of the cloud gems that come with Lumberyard.

**To enable the CloudGemSamples project**

1. Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Click **CloudGemSamples**.

1. In the upper-right corner of the Project Configurator, click **Set as default**.

1. Close the Project Configurator.

### Step 4: Add Administrator Credentials to Lumberyard

To start managing a Cloud Canvas project, take the IAM user credentials you generated earlier and load them into a profile that Cloud Canvas can reach easily. You can do this through either Lumberyard Editor or a command line prompt.

**To enter your credentials in Lumberyard Editor**

1. Launch Lumberyard Editor by any one of these methods:
   + From the desktop, double-click the Lumberyard Editor icon. ![[Image NOT FOUND]]
   + From Lumberyard Setup Assistant, on the **Summary** page, click **Launch Editor**.
   + For Visual Studio 2017, navigate to the `lumberyard-version\dev\Bin64vc141` directory and double-click `Editor.exe`.

1.  From Lumberyard Editor, choose **AWS**, **Credentials manager**.
![[Open Credentials manager]]

1. In the **Credentials Manager** dialog, click **Add profile**.
![[Click Add profile]]

1. In the **Add profile** dialog box, enter the following information:
   + For **Profile name**, enter a name of your choice (for example, **CloudCanvasAdmin**).
   + For **AWS access key** and **AWS secret key**, enter the access key and secret key.

![[Enter profile information for your AWS account in Lumberyard Editor]]
**Important**
Never pass these credentials along to anyone or commit them to source control. Whoever holds them effectively owns your AWS account, and a bad actor could rack up charges on it.

1. Click **Save**.

1. In **Credentials Manager**, click **OK**.
![[Profile added in the Credentials Manager.]]

You've now built a profile for administering a Cloud Canvas project. That profile name is bound to your credentials and stored locally on your machine in your AWS credentials file, which normally sits in your `C:\Users\user_name\.aws\` directory. Conveniently, other tools, among them the [AWS Command Line Interface] and the [AWS Toolkit for Visual Studio], can read these same credentials.

### Step 5: Upload Resources to AWS and Create a Deployment

You're now set to have the resources your project defines created in AWS.

There are two parts to this:

1. Standing up a project stack in AWS to hold whatever resources your cloud gems call for.

1. Standing up a deployment. Think of a deployment as its own self-standing copy of your project's AWS resources earmarked for one purpose, say development, testing, or production.

**To upload resources to AWS**

1.  From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Resource Manager**.

1. In **Resource Manager**, click **Upload all resources**.
![[Upload all resources in AWS.]]

1. In the **Initialize Resource Manager** dialog box, click **Yes**.
![[Initialize Resource Manager]]

1. In the **Initialize Cloud Canvas Resource Manager** dialog box, review the fields provided.
![[Provide a project stack name, AWS profile, and AWS region]]
   + **Project stack name** – This name defaults to the name of your project. You can provide a different name if you want.
   + **AWS profile** – This is the profile that you prepared in the previous procedure. You can click **Edit** to edit this profile or **Add profile** to add another profile.
   + **AWS region** – This defaults to **us-east-1**, which supports all Lumberyard cloud gems. Not all cloud gems are supported in all AWS regions.

1. Click **Create**. The **Progress log** indicates **Operation in progress**. Creating the project stack in AWS takes about 5 to 10 minutes.
![[Project stack creation in progress]]

1. In the **Create deployment** dialog box, enter a name for your deployment (for example, **dev**, **test**, or **prod**).
![[Enter a deployment name]]

1. Click **Create**. The deployment operation takes about 10 minutes.

### Step 6: Learn More

Have a look at the following resources.

****

| Task | Topic |
| --- | --- |
| Learn more about each of the cloud gems (including cloud gems not in the CloudGemSamples project) | [Cloud Gems](cloud-canvas-cloud-gems-intro.md) |
| Add additional gems and cloud gems to a project | [Enabling Gems](gems-system-using-project-configurator.md) |
| Use the AWS Management Console to see your resources in AWS | [Inspect Your Resources in AWS](cloud-canvas-tutorial-inspect.md) |
| Create security groups for Cloud Canvas team management | [Create IAM Users and Groups to Administer Cloud Canvas Teams](cloud-canvas-tutorial-team-admin.md) |
| Create your own cloud gems | [Creating a Cloud Gem](cloud-canvas-cgf-getting-started-create-gem.md) |
| Remove the resources that you created in AWS | [Delete Your Cloud Canvas Deployments and Resources](cloud-canvas-how-to-delete-deployments.md) |

## Inspect Your Resources in AWS

### Inspect Your Resources in AWS

This topic walks you through signing in to the AWS Management Console and using it to look over the AWS CloudFormation stacks you created.

**To sign in to the AWS Management Console as your IAM user**

1. Pull up the AWS account ID you got when you opened your AWS account. That account ID is what you'll sign in with as your *CloudCanvasAdmin* IAM user.

1. In a web browser, enter the following URL with your account ID:

```
https://My_AWS_Account_ID.signin.aws.amazon.com/console/
   ```

So if your AWS account ID happened to be *1234-5678-9012*, your sign-in address would be `https://123456789012.signin.aws.amazon.com/console/`.

It's handy to bookmark your URL so you have it later on.
**Tip**
When bookmarking your account's sign-in page, type the sign-in URL into the bookmark entry by hand. Steer clear of your browser's bookmark feature, because redirects can hide the real sign-in URL.

1. Enter the *CloudCanvasAdmin* IAM user name that you created.

1. Enter the password for the user and choose **Sign In**.

That's it, you're signed in to the AWS Management Console.

**To inspect your resources in AWS**

1. Check that the AWS region shown at the top right of the console matches the one you chose when Cloud Canvas deployed its resources back in [Step 5](cloud-canvas-tutorial.md#cloud-canvas-tutorial-upload-resources-to-aws-and-create-a-deployment) of the tutorial. The US East (N. Virginia) Region is the one this tutorial uses.

1. Do one of the following:
   + In the **AWS services** search box, enter **CloudFormation**, and then click **CloudFormation**.
   + Expand **All services** and under **Management Tools**, click **CloudFormation**.

1. The **Stacks** page lays out each individual stack created for your cloud gems and your deployment.
![[AWS CloudFormation stacks visible in the AWS Management Console.]]
**Note**
While a stack update operation is still running, the stack reads **UPDATE-IN-PROGRESS**; once it's done, the status reads **CREATE-COMPLETE**. Clicking the **Refresh** icon ![[Image NOT FOUND]] brings the status current.

## Managing Cloud Canvas Profiles

### Managing Cloud Canvas Profiles

Turn to the **Credentials Manager** in Lumberyard Editor, or to the command line, to look after one or more AWS profiles supplying the credentials your AWS account requires.

A profile gets stored locally on your machine in your AWS credentials file, which normally sits in your `C:\Users\<user name>\.aws\` directory. Those credentials are also readable by the [AWS Command Line Interface] and the [AWS Toolkit for Visual Studio].

**Important**
Keep these credentials private and out of version control entirely. Because they confer authority over your whole AWS account, anyone hostile who obtains them could drive up your bill.

For more information, see the AWS security credentials documentation.

**To open Credentials Manager**
+  Open **Credentials Manager** by either of these routes:
  +  In Lumberyard Editor, click **AWS**, **Credentials manager**.
  + In **Cloud Canvas Resource Manager**, click the name of the current profile in the Resource Manager toolbar:
![[Image NOT FOUND]]

The **Credentials Manager** is where you pick an existing AWS profile, edit one, or add a fresh AWS profile.

![[Image NOT FOUND]]

Click **Edited selected profile** to change an existing AWS profile, or **Add profile** to create one.

While you add or edit a profile, Lumberyard asks you for these:

**Profile name** – Whatever label you want this profile to go by.

**AWS Secret Key** – Your account's AWS secret key, required for reaching it.

**AWS Access Key** – Your account's AWS access key, required for reaching it.

**To add your credentials by using the command line**

1. Open a command line window and switch to the root Lumberyard directory, the `dev` subdirectory inside your Lumberyard installation directory (for instance, `C:\lumberyard_version\dev`).

1. Type the command below at the prompt and press **Enter**. Swap *<profile-name>* for a name you choose (for instance,* CloudCanvasAdminProfile*), and swap *<secret-key>* and *<access-key>* for your AWS account's secret key and access key.

```
   lmbr_aws profile add --profile <profile-name> --make-default --aws-secret-key <secret-key> --aws-access-key <access-key>
   ```

Passing `--make-default` sets the profile as your default for Cloud Canvas. Once a default is in place, neither working in Lumberyard Editor nor issuing an `lmbr_aws command` requires you to spell out the profile again.

## Cloud Canvas Tools in Lumberyard Editor

### Cloud Canvas Tools in Lumberyard Editor

Connecting your game to AWS is made simple by the tools built into Lumberyard Editor. As a starting point, click **AWS** in the Lumberyard Editor menu bar:

![[AWS menu]]

Options on the **AWS** menu are as follows:
+  **Credentials manager** – Pick or administer the AWS profile (or profiles) whose credentials let you into your AWS account. For more information, see [Managing Cloud Canvas Profiles](cloud-canvas-ui-credentials-manager.md).
+  **Cloud Canvas** – Choose from among the following options:
![[Cloud Canvas menu]]
  + **Select a Deployment** – Tell Lumberyard Editor which of the project's AWS resource sets it should be operating on. For more information, see [Making a Cloud Canvas Deployment Active](cloud-canvas-ui-select-deployment.md).
  + **Cloud Canvas Resource Manager** – Set up and look after the AWS resources behind your Lumberyard project. For the concepts behind resource manager, see [Understanding Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md).
  + **Dynamic Content Manager** – Handle delivering dynamic content updates to your game by way of AWS. For more information, see [Using Dynamic Content Manager](cloud-canvas-cloud-gem-dc-manager.md).
+  **Commerce** – Pick from these ways to make money off your game:
  + Produce game-themed T-shirts.
  + Get your Windows and macOS apps out to customers.
+  **GameLift** – Lean on the Amazon GameLift service to stand up and scale session-based multiplayer games quickly without paying anything up front. For more information, see [Amazon GameLift]. The **GameLift** menu itself also has links to more information.
+  **Open AWS Console** – Jump straight to the main AWS Management Console as well as the individual consoles for Amazon Cognito, DynamoDB, Amazon S3, and Lambda:
![[Open the AWS Management Console]]

These links connect to AWS using whichever AWS profile is currently active. Which profile that is can be set through **Credentials Manager**.

## Working with Deployments

### Working with Deployments

**Topics**
+ [Create Deployment](#cloud-canvas-ui-rm-create-deployment)
+ [Deployment Status Table](#cloud-canvas-ui-rm-deployment-status-table)
+ [Individual Deployment Nodes](#cloud-canvas-ui-rm-individual-deployment)
+ [Making a Cloud Canvas Deployment Active](cloud-canvas-ui-select-deployment.md)
+ [Testing Different Mappings](cloud-canvas-testing-different-mappings.md)
+ [Using Protected Deployments](cloud-canvas-protected-deployments.md)
+ [Deleting Cloud Canvas Deployments and Their Resources](cloud-canvas-how-to-delete-deployments.md)

Think of a deployment as a self-contained copy of the AWS resources your game draws on. They come in handy for keeping game lifecycle phases, development, test, production, cleanly apart. Over in the resource manager navigation pane, the **Deployments** node reports where each of your project's deployments stands, and it's also where you go to spin up a new one.

![[Deployments]]

**Note**: Select the **Deployments** node while no AWS profile is set up and Lumberyard will ask you for one. Without a profile, the status of the project's deployments can't be shown. For more information, see [Managing Cloud Canvas Profiles](cloud-canvas-ui-credentials-manager.md).

### Create Deployment

Click **Create deployment** to start the creation of a deployment:

![[Create deployment]]

The first time you upload resources, the dialog may instead look like this:

![[Create deployment message]]

Supply a value for **Deployment name**. Lumberyard tacks that name onto the project stack name to form an AWS CloudFormation stack for the deployment.

Click **OK** to launch the deployment creation. A node for the deployment then turns up under **Deployments** in the resource manager navigation pane, while over in the detail pane the [Viewing the Cloud Canvas Progress Log](cloud-canvas-ui-rm-progress-log.md) lays out how the creation is going.

### Deployment Status Table

For each deployment, the **Deployment status** table reports the state of its AWS CloudFormation stack, with **Deployment** giving the deployment name. The other fields in the table are described under [Stack Resources Table](cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](cloud-canvas-ui-rm-project-stack.md) section.

### Individual Deployment Nodes

Each child node beneath the **Deployment** node stands for one of the Lumberyard project's deployments. Selecting a **Deployment** node makes the detail pane display that deployment's current status.

![[Deployment detail pane]]

**Note**
Select a **Deployment** node while no AWS profile is set up and Lumberyard will ask you for one. Without a profile, the status of the project's deployments can't be shown. For more information, see [Managing Cloud Canvas Profiles](cloud-canvas-ui-credentials-manager.md).

### Individual Deployment Status Table

The state of the AWS CloudFormation stack for the chosen deployment is reported by the **<Deployment Name> deployment status** table. What that table contains is described under [Project Stack Status Table](cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-project-stack-status-table) in the [Working with Project Stacks ](cloud-canvas-ui-rm-project-stack.md) section.

### Upload All Resources

Click **Upload all resources** to kick off modifying, creating, or deleting resources in the current AWS deployment so they line up with your local definitions for every resource group.

### Delete Deployment

Click **Delete deployment** to begin tearing the deployment's resources out of AWS. Doing so removes the resources defined by all resource groups.

![[Delete deployment]]

For more information about deleting deployments, see [Deleting Cloud Canvas Deployments and Their Resources](cloud-canvas-how-to-delete-deployments.md).

### Stack Resources Table

For the chosen deployment, the **Stack resources** table reports the state of every resource defined across all its resource groups. The fields in that table are described under [Stack Resources Table](cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](cloud-canvas-ui-rm-project-stack.md) section.
