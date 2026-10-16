# Using the Cloud Gem Framework Command Line

<a id="source-using-the-cloud-gem-framework-command-line-custom-resources"></a> <a id="source-overview"></a> <a id="source-using-the-cloud-gem-framework-command-line"></a> <a id="source-using-the-cloud-gem-framework-command-line-1"></a> <a id="source-commands"></a> <a id="source-add-service-api-resources"></a> <a id="source-create-portal-administrator"></a> <a id="source-generate-service-api-code"></a>

The `lmbr_aws cloud-gem-framework` command line is what you reach for when working with Cloud Canvas [Cloud Gems](../framework/getting-started-with-the-cloud-gem-framework.md) and the [Cloud Gem Framework Service API](../framework/cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md).

**Note**
General details about the `lmbr_aws` command line tool, such as shared syntax, configuration, and arguments, live in [Using the Cloud Canvas Command Line](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md).

### Commands

What follows are the specifics of the `lmbr_aws cloud-gem-framework` commands.

### add-service-api-resources

Adds to a resource group the resources that back a `swagger.json` file-based service API.

The `add-service-api-resources` command recognizes the arguments below:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group or cloud gem to name.
+ `--force`

Optional. Overwrites resource definitions that already exist. Without it, existing definitions sharing the same names are left alone.

For more on the `add-service-api-resources` command, refer to [Resources](../cloud-gems/communicating-to-clients-from-a-cloud-gem/resources.md) in the [Cloud Gem Framework Service API](../framework/cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md) documentation and to [Getting Started with the Cloud Gem Framework](../framework/getting-started-with-the-cloud-gem-framework.md).

### create-portal-administrator

Sets up a Cloud Gem Portal administrator account when one does not already exist.

The `create-portal-administrator` command recognizes the following argument:
+ `--silent-create-admin` – Carries out the command while producing no output.

### generate-service-api-code

Builds the component and Lambda function code for a service API defined in a gem or resource group `swagger.json` file. The output code lands in subdirectories beneath the `\dev\Gems\<gem-name>\Code` directory.

The `generate-service-api-code` command recognizes the arguments below:
+ `--gem {gem-path}` or `-g {gem-path}`, `--resource-group {resource-group-path}` or `-r {resource-group-path}`

Required. Points to the cloud gem or resource group subdirectory that supplies the `swagger.json` file used for code generation (for instance, `C:\lumberyard_version\dev\Gems\MyCloudGem\v1`).
+ `--component-client-path {component-client-path}`

Optional. Where the component client code files `<gem-name>ClientComponent.h` and `<gem-name>ClientComponent.cpp` are written. By default they go to the `\dev\Gems\{cloud-gem-name}\vN\Code\AWS\ServiceApi` directory.
+ `--update-waf-files`

Optional. Lists the generated `.h` and `.cpp` code files in the `.waf_files` file under the gem's `\dev\Gems\<gem name>\Code` subdirectory. That `.waf_files` file is the manifest the Waf build of the gem reads.

Below is a sample `.waf_files` file for a gem named `MyCloudGem`. Its complete path is `\dev\Gems\MyCloudGem\Code\mycloudgem.waf_files`.

```
  {
      "auto": {
          "Include": [
              "Include/MyCloudGem/MyCloudGemBus.h", 
              "AWS/ServiceApi/MyCloudGemClientComponent.h"
          ], 
          "Source": [
              "Source/MyCloudGemModule.cpp", 
              "Source/MyCloudGemSystemComponent.cpp", 
              "Source/MyCloudGemSystemComponent.h", 
              "AWS/ServiceApi/MyCloudGemClientComponent.cpp"
          ]
      }, 
      "none": {
          "Source": [
              "Source/StdAfx.cpp", 
              "Source/StdAfx.h"
          ]
      }
  }
```

For more on the `generate-service-api-code` command, refer to [Generating a Game Client](../framework/game-clients.md) and [Getting Started with the Cloud Gem Framework](../framework/getting-started-with-the-cloud-gem-framework.md) For more about Waf, refer to [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md).
