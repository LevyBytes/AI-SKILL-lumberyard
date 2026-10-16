# Managing Cloud Canvas Profiles: Managing Cloud Canvas Profiles

<a id="source-managing-cloud-canvas-profiles"></a> <a id="source-managing-cloud-canvas-profiles-1"></a>

Turn to the **Credentials Manager** in Lumberyard Editor, or to the command line, to look after one or more AWS profiles supplying the credentials your AWS account requires.

A profile gets stored locally on your machine in your AWS credentials file, which normally sits in your `C:\Users\<user name>\.aws\` directory. Those credentials are also readable by the [AWS Command Line Interface] and the [AWS Toolkit for Visual Studio].

**Important**
Keep these credentials private and out of version control entirely. Because they confer authority over your whole AWS account, anyone hostile who obtains them could drive up your bill.

For more information, see the AWS security credentials documentation.

**To open Credentials Manager**
+  Open **Credentials Manager** by either of these routes:
  +  In Lumberyard Editor, click **AWS**, **Credentials manager**.
  + In **Cloud Canvas Resource Manager**, click the name of the current profile in the Resource Manager toolbar:
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-credentials-manager.md)

The **Credentials Manager** is where you pick an existing AWS profile, edit one, or add a fresh AWS profile.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-credentials-manager.md)

Click **Edited selected profile** to change an existing AWS profile, or **Add profile** to create one.

While you add or edit a profile, Lumberyard asks you for these:

**Profile name** – Whatever label you want this profile to go by.

**AWS Secret Key** – Your account's AWS secret key, required for reaching it.

**AWS Access Key** – Your account's AWS access key, required for reaching it.

**To add your credentials by using the command line**

1. Open a command line window and switch to the root Lumberyard directory, the `dev` subdirectory inside your Lumberyard installation directory (for instance, `C:\lumberyard_version\dev`).

1. Type the command below at the prompt and press **Enter**. Swap *&lt;profile-name&gt;* for a name you choose (for instance,* CloudCanvasAdminProfile*), and swap *&lt;secret-key&gt;* and *&lt;access-key&gt;* for your AWS account's secret key and access key.

```
   lmbr_aws profile add --profile <profile-name> --make-default --aws-secret-key <secret-key> --aws-access-key <access-key>
```

Passing `--make-default` sets the profile as your default for Cloud Canvas. Once a default is in place, neither working in Lumberyard Editor nor issuing an `lmbr_aws command` requires you to spell out the profile again.
