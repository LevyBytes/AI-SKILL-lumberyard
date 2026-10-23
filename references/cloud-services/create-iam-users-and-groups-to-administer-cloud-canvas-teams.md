# Create IAM Users and Groups to Administer Cloud Canvas Teams: Create IAM Users and Groups to Administer Cloud Canvas Teams

<a id="source-create-iam-users-and-groups-to-administer-cloud-canvas-teams"></a> <a id="source-create-iam-users-and-groups-to-administer-cloud-canvas-teams-1"></a>

To govern how your team members reach AWS resources, you create IAM users, gather them into a group, and then attach the right Cloud Canvas customer managed policies to that group. Cloud Canvas builds policies for your IAM users that are tighter than an administrator's, and you can apply them so team members don't run up charges without administrator sign-off.

**To create IAM users and a user group with managed policies**

1. Sign in to the AWS Management Console with your *CloudCanvasAdmin* credentials. See [Inspect Your Resources in AWS](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial-inspect.md).

1. Do one of the following:
   + In the **AWS services** search box, enter **IAM**, and then click **IAM**.
   + Expand **All services** and under **Security, Identity & Compliance**, click **IAM**.

1. In the navigation pane, click **Users**.

1. Click **Add user**.

1. On the **Add user** page, in the **User name** box, enter an IAM user name for a team member.

Allowed in the user name are letters, digits, plus (+), equal (=), comma (,), period (.), at (@), underscore (-), and hyphen (-). Casing doesn't matter, and it can run up to 64 characters.

1. For each additional user, click **Add another user**, and then enter a user name.

1. Under **Select AWS access type**, select **Programmatic access** and/or **AWS Management Console access**, depending on the access that you want each user to have.

Choose **AWS Management Console access** and the **Console password** and **Require password reset** options show up.
   + **Console password** – Either type in a password yourself or let one be auto-created for you (the default).
   + **Require password reset** – Forces each user to set a new password the first time they log in afterward. It comes selected by default.

1. Click **Next: Permissions**.

1. Click **Create group** to create an IAM group for your new users.

1. On the **Create group** page, for **Group name**, enter a name for the group (for example, *CloudCanvasDevelopers*).

Allowed in the group name are letters, digits, plus (+), equal (=), comma (,), period (.), at (@), underscore (-), and hyphen (-). Casing doesn't matter, and it can run up to 128 characters.

1. Locate the IAM customer managed policy Cloud Canvas generated on your behalf by clicking **Filter policies** and then choosing **Customer managed**.

1. Check off whichever policies belong on the group. The table below is there to help you work out which ones to add.

   | Policy | Description |
   | --- | --- |
   | `DeploymentAccess` | Read-only access to one deployment stack's information, chiefly to describe the resources the stack uses. |
   | `DeploymentAdminRestrictions` | Not for use. |
   | `DeploymentOwnerAccess` | Full access to the deployment stack. |
   | `ProjectAccess` | Read-only access to the project stack's configuration. |
   | `ProjectAdminRestrictions` | Not for use. |
   | `ProjectOwnerAccess` | Full access to the project stack and its deployments. |
   | `ServiceLambdaExecution` | Not for use. |

1. Click **Create group**.

1. Click **Next: Review**. The **Review** page lists the user names that you created and summarizes the permissions that are to be granted.

1. Click **Create users**.

With your users successfully created, you can read off the access key ID, secret access key, and auto-generated password for each new one. You also have the option to email users their instructions for signing in to the AWS Management Console.

1. Click **Download .csv** to download a `.csv` file that has the keys for all the users that you created. Make sure you preserve the credentials in a safe place.
**Important**
Beyond this point, the AWS Management Console won't show you the secret access key again. It's on you to get each user their keys securely.
Keeping your team and your AWS account safe is your job as an administrator. Some best practices and options for handling your team's access keys are laid out by Amazon on the [Managing Access Keys for IAM Users] page in the *IAM User Guide*, and you're urged to read it closely.

1. Click **Close**.

After that, have your team members open Lumberyard Editor and set up their AWS profiles using the credentials you handed out.

**To have users create AWS profiles**

1. In Lumberyard Editor, have each user choose **AWS**, **Credentials manager**.

1. Have the user enter a new profile name and his or her access and secret access keys.
**Important**
 Impress on your users how important it is to keep their keys secure and never share them.

For details on how many groups and users an AWS account allows, see [Limitations on IAM Entities and Objects] in the *IAM User Guide*.
