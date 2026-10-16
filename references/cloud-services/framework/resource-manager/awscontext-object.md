# AWSContext Object: AWSContext Object

<a id="source-awscontext-object"></a>

Helper functions and properties tied to AWS clients and credentials live on the `AWSContext` object.

You obtain an `AWSContext` object instance from the `aws` property on a `Context` object.

****

| `Name` | Description |
| --- | --- |
| assume_role(logical_role_id, deployment_name) | Takes on a role using the current AWS credentials. Any new clients made through the `client` function then run on the temporary credentials that assuming the role produced. Those credentials last 3600 seconds (5 minutes). The `logical_role_id` parameter may be the logical name of an `AWS::IAM::Role` resource declared in the `project-template.json` or `deployment-access-template.json` files. For a role declared in the `deployment-access-template.json` file, the `deployment_name` pins down which actual role gets assumed. |
| client(service_name, region=None, use_role=True) | Builds a Python AWS API (boto3) client for the AWS service you name. When `use_role` is `True`, the client runs on the credentials produced by the earlier `assume_role` call. What comes back wraps the real boto3 client object. That wrapper records every API call attempt and response when `lmbr_aws` is passed the `--verbose` option, which helps with debugging. The wrapper also retries with exponential back off. |
| get_credentials_file_path() | Hands back the full path to the .aws/credentials file. |
| get_default_profile() | Fetches the name of the AWS credentials profile applied by default whenever clients are made. |
| get_temporary_credentials(logical_role_id, deployment_name, duration_seconds) | Produces temporary credentials by assuming a role with the current credentials. The `logical_role_id` parameter may be the logical name of an `AWS::IAM::Role` resource declared in the `project-template.json` or `deployment-access-template.json` files. For a role declared in the `deployment-access-template.json` file, the `deployment_name` identifies which actual role gets assumed. What's returned is a Python `dict` carrying these properties: `AccessKeyId` `SecretAccessKey` `SessionToken` |
| load_credentials() | Hands back an AWSCredentials object holding the data read out of the .aws/credentials file. |
| profile_exists(profile_name) | Reports whether the named profile is present in the .aws/credentials file. |
| save_credentials(credentials) | Writes a modified AWSCredentials object back into the .aws/credentials file. |
| session | The boto3 session object that client() relies on. |
| set_default_profile | Picks the AWS credentials profile to apply when clients are made. Doing so resets the session property. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
