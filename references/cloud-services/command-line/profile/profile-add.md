# profile add: profile add

<a id="source-profile-add"></a>

Add an AWS profile into the AWS command line tool configuration.

On top of the [Common Arguments](../common-arguments.md), the `profile add` command takes these arguments:
+ `--aws-access-key{accesskey}`

Required. The AWS access key tied to the added profile.
+ `--aws-secret-key{secretkey}`

Required. The AWS secret key tied to the added profile.
+ `--profile {profile-name}` or `-P {profile-name}`

Required. The name of the AWS profile to add.
+ `--make-default`

Optional. Make the freshly added profile the default one.


Prerequisites: [common arguments and configuration](../common-arguments.md).
