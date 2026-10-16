# --cleanup: --cleanup

<a id="source---cleanup"></a>

Unlike the other lmbr_aws commands, the cleanup command opens the way a command argument does, with a leading two '--'. In the example below, swap *{cleanup-command-parameters}* for any of the valid cleanup arguments shown in the list that follows.

```
lmbr_aws --cleanup {cleanup-command-parameters}
```

On top of the [Common Arguments](common-arguments.md), the `cleanup` command takes these arguments:
+ `--aws-access-key {aws-access-key}`

The AWS access key to use.
+ `--aws-secret-key {aws-secret-key}`

The AWS secret key to use.
+ `--delete-global-resources`

Optional. When the `--region` argument is given, removes global resources like IAM roles and Amazon S3 buckets. Disregarded if `--region` is left out.
+ `--confirm-deletion`

Optional. Paired with `--delete-global-resources` to confirm you grasp that AWS resources will be removed. Handy for automation.
+ `--prefix {prefix [prefix...]}`

Optional. Removes stacks and Amazon S3 buckets in AWS bearing the prefixes you specify.
+ `--except {exception [exception...]}`

Optional. Spares resources whose names start with the exceptions you give. Useful, say, for clearing out old results while a test is still running.
+ `--profile {profile}`

Optional. The AWS profile to use. Falls back to the default AWS profile. AWS access and secret keys win out over the profile when they're set.
+ `--region {region}`

Optional. The AWS region to use. Falls back to `us-east-1`.

For more on the cleanup tool, see [Freeing Up AWS Resources](../freeing-up-aws-resources/the-cloud-canvas-cleanup-tool.md).


Prerequisites: [common arguments and configuration](common-arguments.md).
