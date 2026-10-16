# Using Shared Code: Using Shared Code

<a id="source-using-shared-code"></a> <a id="source-using-shared-code-1"></a>

A service API is added to a resource group by the `lmbr_aws cloud-gem-framework` [add-service-api-resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line-cgf.md#cloud-canvas-command-line-cgf-add-service-api-resources) command. Before Lumberyard version 1.10, it copied the service Lambda code that dispatches service API calls out of the `CloudGemFramework\AWS\resource-manager-code\default-resource-group-content\lambda-function-code` directory and into the resource group's `lambda-function-code` directory.

A general purpose code sharing mechanism arrived in version 1.10. It lets you ship a single copy of the service API dispatch code across every Lambda function that needs it. Put the code you want shared into a subdirectory of a gem's `AWS\common-code` directory. That subdirectory's name becomes the name of the code package.

An `.import` file may sit in a gem's AWS directory or in a project's resource group directory. To signal that the code leans on a set of named packages, the file can go into any of these directories:
+ `lambda-code\<lambda-name>\`
+ `lambda-function-code\`
+ `<lambda-name>-lambda-code\`
+ `resource-manager-code\`
+ `common-code\<package-name>\`

Add dependencies recursively by way of the `common-code\<package-name>\` directory. New to Lumberyard 1.10 is the `lambda-code\<lambda-name>\` directory. The [Lambda Code Directories](../resource-definitions/template-extension-files.md) topic covers that directory.

The`.import` file takes the format below:

```
<gem-name>.<package-name>
<gem-name>.<package-name>
...
```

What the entries in the `.import` file tell the Cloud Gem framework is to pull in the contents of the named gem's `AWS\common-code\<package-name>` directory. For Lambda code, that directory's contents land in the `.zip` file alongside the other Lambda code. As resource manager loads the code named by `sys.path` (Python's default module search path, otherwise `PYTHONPATH`), the `resource-manager-code` directory gets folded into that path.

You will find the service API dispatch code at `Gems\CloudGemFramework\v<N>\AWS\common-code\LambdaService`. Code for reaching injected settings lives in the `Gems\CloudGemFramework\v<N>\AWS\common-code\LambdaSettings` directory.
