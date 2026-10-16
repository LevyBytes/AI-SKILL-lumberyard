# Using the Cloud Gem Framework Command Line

<a id="source-open-cloud-gem-portal-open-portal-cloud-gem-portal"></a> <a id="source-remove-service-api-resources"></a> <a id="source-service-api-process-swagger"></a> <a id="source-upload-cloud-gem-portal-upload-portal"></a>

Mints a presigned URL and launches the Cloud Gem Portal in your default browser with it.

The `open-cloud-gem-portal` command and its equivalents recognize the arguments below:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. When the *{role-name}* given in `--role` is a deployment access role, this picks the deployment to use. Leave `--deployment` off and the project's default deployment applies.
+ `--duration-seconds {duration-in-seconds}`

Optional. How many seconds pass before the URL and temporary credentials expire. Use this to change the session length.
+ `--show-current-encryption-object`

Optional. Prints the Cloud Gem Portal's active AES passphrase and initialization vector without producing a fresh encrypted payload.
+ `--show-encryption-object`

Optional. Prints, for the encryption object the Cloud Gem Portal decrypts Lumberyard's data with, the freshly minted AES passphrase together with its initialization vector.
+ `--role {role-name}`

Names an IAM role for the Cloud Gem Portal website to assume. It can be `ProjectOwner`, `DeploymentOwner`, or any other project or deployment access role. The credentials drawn from the `~/.aws/credentials` file have to be capable of assuming the named role.

### remove-service-api-resources

Strips out of a resource group the resources backing a `swagger.json` file–based service API operation.

The `remove-service-api-resources` command recognizes the arguments below:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group to name.

### service-api-process-swagger

Reads the Cloud Canvas extension objects declared in a `swagger.json` file and emits swagger definitions ready for import into Amazon API Gateway.

The `service-api-process-swagger` command recognizes the arguments below:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group to name.
+ `--input {file-path}`

Optional. The file the `swagger` JSON is read from. For cloud gems shipped with Lumberyard, this defaults to `dev\Gems\{gem-name}\swagger.json`.
+ `--output {file-path}`

Optional. The file the processed swagger JSON is written to. By default it goes to `stdout` (the command line console window).

For more on the `service-api-process-swagger` command, refer to [Cloud Gem Framework Extension Object](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cgf-extension-object.md).

### upload-cloud-gem-portal, upload-portal

Sends up all Cloud Gem Portal content.

The `upload-cloud-gem-portal` command and its `upload-portal` equivalent recognize the arguments below:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The deployment whose portal content gets uploaded. Omit it and the default deployment is updated.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. The resource group whose portal content gets uploaded. By default, portal content for every resource group is uploaded.
+ `--project`

Optional. Specifies that the project's global portal content is updated rather than the deployment and resource group content.


Prerequisites: [owning section or bus context](commands.md).
