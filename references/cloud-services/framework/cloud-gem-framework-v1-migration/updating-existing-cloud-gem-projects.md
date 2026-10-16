# Updating Projects and Cloud Gems to Version 1\.0\.0 of the Cloud Gem Framework

<a id="source-updating-projects-and-cloud-gems-to-version-1-0-0-of-the-cloud-gem-framework-making-a-custom-lambda-function-available-to-script-canvas-using-the-aws-script-behaviors-cloud-gem-compute-farm-cloud-gem"></a> <a id="source-overview"></a> <a id="source-updating-projects-and-cloud-gems-to-version-100-of-the-cloud-gem-framework"></a> <a id="source-updating-projects-and-cloud-gems-to-version-100-of-the-cloud-gem-framework-1"></a> <a id="source-updating-existing-cloud-gem-projects"></a> <a id="source-update-the-projects-aws-directory"></a> <a id="source-update-the-projects-resource-group-directories"></a>

Any gem built on top of the [Cloud Gem Framework](../../cloud-gems-overview.md) counts as a cloud gem. From Lumberyard 1.10 onward (which shipped Cloud Gem Framework 1.0.0), the new [gem versioning support](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-rm-versioning.md) takes most of the friction out of bringing Lumberyard cloud gem projects up to date. Projects and gems that predate Cloud Gem Framework 1.0.0, though, still have to be migrated by hand.

### Updating Existing Cloud Gem Projects

Bringing an older cloud gem project current means editing two things: the project's `gems.json` file and its runtime configuration.

**To update an existing Lumberyard project**

1. Open the project's `dev\<project-name>\gems.json` file and locate the `CloudGemFramework` entry. Set its `Version` to `1.0.0` and its `Path` to `Gems/CloudGemFramework/v1`, matching the snippet below.

```
           {
               "Path": "Gems/CloudGemFramework/v1",
               "Uuid": "6fc787a982184217a5a553ca24676cfa",
               "Version": "1.0.0",
               "_comment": "CloudGemFramework"
           }
```

1. Open a command prompt window and refresh the project's runtime configuration by running the command below.

```
   dev\Tools\LmbrSetup\Win\lmbr.exe projects populate-appdescriptors -projects <project-name>
```

To read more on `populate-appdescriptors`, consult [Projects Commands](../../../projects/projects-commands.md) within the [Managing Game Projects with Lmbr.exe](../../../projects/managing-game-projects-with-lmbr-exe.md) reference.

### Update the Project's AWS Directory

Refreshing the project's AWS directory requires removing the project, deployment access, and deployment template files. First, though, preserve any roles or resources you added before those template files go away.

**To update the AWS directory**

1. Remove the `<project>\AWS\project-code` directory. Should you have modified this code, carry those edits forward by updating the contents of the `CloudGemFramework\vN\lambda-code` directory.

1. Had you added roles or other resources to `<project>\AWS\project-template.json`, make a `<project>\AWS\project-template-extensions.json` file and move those resource definitions across into `project-template-extensions.json`.

1. Remove the `<project>\AWS\project-template.json` file.

1. Had you added roles or other resources to `<project>\AWS\deployment-access-template.json`, make a `<project>\AWS\deployment-access-template-extensions.json` file and move those resource definitions into `deployment-access-template-extensions.json`.

1. Remove the `<project>\AWS\deployment-access-template.json` file.

1. Had you added resources to `<project>\AWS\deployment-template.json`, make a `<project>\AWS\deployment-template-extensions.json` file and move those resource definitions into `deployment-template-extensions.json`.

1. Remove the `<project>\AWS\deployment-template.json` file.

### Update the Project's Resource Group Directories

For any resource group that has no Lambda resources, its Lambda code directories can simply be deleted.

**To remove Lambda code directories from a project resource group**

1. Across every `<project>\AWS\resource-group\<resource-group-name>` directory, inspect whether its `resource-template.json` file declares AWS Lambda function resources.

1. When the `resource-template.json` file declares no Lambda resources, remove these directories:
   + `<project>\AWS\resource-group\<resource-group-name>\lambda-function-code`
   + `<project>\AWS\resource-group\<resource-group-name>\<lambda-name>-lambda-code `

1. When the `resource-template.json` file does declare AWS Lambda function resources, carry out the steps in [Updating Lambda Code](updating-existing-cloud-gems.md).
