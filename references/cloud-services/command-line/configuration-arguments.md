# Configuration Arguments: Configuration Arguments

<a id="source-configuration-arguments"></a>

The arguments below let you override the AWS configuration coming from every other source:
+ `--assume-role{role-name}` or `-R {role-name}` – Names the IAM role to assume when carrying out the requested actions. The credentials in `~/.aws/credentials` must be permitted to assume that role.
+ `--aws-access-key {access-key}` – The AWS access key to use.
+ `--aws-secret-key {secret-key}` – The AWS secret key to use.
+ `--profile {profile-name}` or `-P {profile-name}` – The AWS command line tool profile to use.
