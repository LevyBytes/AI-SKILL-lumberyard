# `cleanup` Command: `cleanup` Command

<a id="source-cleanup-command"></a>

The `lmbr_aws --cleanup` command removes resources you no longer want from your AWS account.

**Warning**
Keep these points in mind before running the cleanup tool:
Steer clear of the cleanup tool if your project stack name starts with an IAM user name you'd rather keep. Running it anyway can wipe out that IAM user along with its roles and profiles.
Deleting an AWS resource permanently destroys whatever objects are kept in it. Delete an S3 bucket, for instance, and every object inside it goes too.


Prerequisites: [common arguments and configuration](common-arguments.md).
