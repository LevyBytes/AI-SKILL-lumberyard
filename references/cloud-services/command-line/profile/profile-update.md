# profile update: profile update

<a id="source-profile-update"></a>

Update an AWS profile.

On top of the [Common Arguments](../common-arguments.md), the `profile update` command takes these arguments:
+ `--aws-access-key{accesskey}`

Optional. The AWS access key tied to the updated profile. By default the profile's AWS access key is left unchanged.
+ `--aws-secret-key{secretkey}`

Optional. The AWS secret key tied to the updated profile. By default the profile's AWS secret key is left unchanged.
+ `--profile {profilename}` or `-P {profile-name}`

Required. The name of the AWS profile to update.

**Note**
To turn an existing profile into the default, use the [profile default --set *{profile-name}*](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-profile-default) command.


Prerequisites: [common arguments and configuration](../common-arguments.md).
