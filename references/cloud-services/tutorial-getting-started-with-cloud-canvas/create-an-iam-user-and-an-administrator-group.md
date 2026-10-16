# Tutorial: Getting Started with Cloud Canvas: Create an IAM User and an Administrator Group, Step 3: Enable One or More Cloud Gems in Your Project

<a id="source-create-an-iam-user-and-an-administrator-group"></a> <a id="source-step-3-enable-one-or-more-cloud-gems-in-your-project"></a>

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

What switches Cloud Canvas functionality on in Lumberyard is [gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md) and [cloud gems](../framework/cloud-gems.md). A gem is an extension that lets Lumberyard projects share code and assets, and a cloud gem is a gem that taps AWS to deliver connected features. The [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md) is the tool you use to turn gems and cloud gems on in your project.

For this tutorial you'll work with the Lumberyard CloudGemSamples project, which bundles in many of the cloud gems that come with Lumberyard.

**To enable the CloudGemSamples project**

1. Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Click **CloudGemSamples**.

1. In the upper-right corner of the Project Configurator, click **Set as default**.

1. Close the Project Configurator.


Prerequisites: [owning command, object or section context](prerequisites.md).
