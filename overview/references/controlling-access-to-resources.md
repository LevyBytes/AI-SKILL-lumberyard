# Controlling Access To Resources, Improve Security With A Custom Domain Name, Cloud Canvas Software Engineering Guide, Testing Different Mappings

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Controlling Access to Resources; Improve Security with a Custom Domain Name; Cloud Canvas Software Engineering Guide; Testing Different Mappings.

## Controlling Access to Resources

### Controlling Access to Resources

Getting access permissions right is what lets Cloud Canvas Resource Manager keep your project's cloud-connected features secure.

### Access Scenarios and ProjectResourceHandler

There are a handful of access scenarios that Cloud Canvas Resource Manager has to accommodate. You're free to define further roles with finer-grained permissions, but the core requirements are laid out in the table below.

![[Cloud Canvas core access requirement]]

Anyone on a project team needs to be able to stand up resource group stacks holding arbitrary resources, yet must not be able to create or alter roles and policies. That requirement brings real complexity with it. Certain resources, Lambda functions among them, expect the game developer to also supply a role that the resource assumes. So the developer has to be able to create those roles and look after their policies. Handing IAM permissions like that straight to team members, however, would in effect turn them into administrators.

Cloud Canvas Resource Manager threads this needle, delivering the necessary capability while still capping what a team member can do directly, by way of AWS CloudFormation custom resources. Its custom resource handlers live in the `ProjectResourceHandler` Lambda function within the project stack. That Lambda function's execution role (`ProjectResourceHandlerExecution`) holds the permissions Cloud Canvas Resource Manager needs, and those permissions are never extended to project team members.

Take the `Custom::AccessControl` resource, covered in depth further on, as an example: it handles the inline policies on the various roles. It carries those actions out for the project team member. But the `Custom::AccessControl` handler still has to determine what belongs in those policies, and it can't take the team member's word for it. Instead it assembles the data from trusted origins. To pull that off, `AccessControl` reads metadata that AWS CloudFormation holds on resource definitions, and it also builds ARNs for the stack's resources as AWS CloudFormation identifies them. The upshot is that only someone with permission to update the stack can shape the policies built for the resources inside it.

![[Cloud Canvas flow of permissions]]

### Using the Custom::AccessControl Resource

As noted above, the security of Cloud Canvas Resource Manager rests on IAM roles plus the credentials that come from assuming them. Why responsibility for the inline policies on those roles falls to Cloud Canvas Resource Manager is spelled out earlier under [Access Scenarios and ProjectResourceHandler](#cloud-canvas-setting-access-permissions-access-scenarios-and-projectresourcehandler).

This part walks through the data the `Custom::AccessControl` resource handler relies on to configure the project's roles. You have to declare a `Custom::AccessControl` resource in these templates:

****

| Template | Description |
| --- | --- |
| project-template.json | Triggers an update to the policies on whichever roles are declared in the project-template.json file. Such roles may grant reach to any resource declared in any resource group, spanning every deployment. |
| deployment-access-template.json | Triggers an update to the policies on the roles declared in the deployment-access-template.json file. Those roles may grant reach to any resource within a particular deployment. |
| resource-group-template.json | Triggers an update to the policies on the roles declared across the project-template.json and deployment-access-template.json files. Here only the permissions tied to the resource declared in the resource-group-template.json file change. And for roles coming from the deployment-access-template.json file, the update touches only those role instances belonging to the deployment whose resource group stack is involved. |

The diagram that follows depicts this flow. It shows which metadata gets read and which roles get updated as a resource group stack, deployment access stack, or project stack is updated.

![[Configuration of project roles]]

### Custom::AccessControl Resource Definitions

These are the properties the `Custom::AccessControl` resource accepts:

****

| Property | Description |
| --- | --- |
| ConfigurationBucket | Names the configuration bucket belonging to the project. You have to supply this one. |
| ConfigurationKey | Points to the spot inside the configuration bucket that holds the data for the stack operation. The custom resource handler counts on this value being different on every update, though; a property shift like that is what makes AWS CloudFormation fire the custom resource handler on each stack operation. |
| ServiceToken | Names the Lambda function called for the custom resource. It ought to be the project-wide ProjectResourceHandler Lambda function declared in the project-template.json file. |

In the `Custom::AccessControl` resource definition, the `DependsOn` attribute has to enumerate the resources below.
+ Every resource across the `project-template.json`, `deployment-access-template.json`, or `resource-group-template.json` files that supplies permissions metadata.

+ Every `AWS::IAM::Role` resource carrying `RoleMapping` metadata.

+ Any custom resources that bring implicit roles into being, such as `Custom::LambdaConfiguration` and `Custom::ServiceApi` resources.

Let the AWS CLI handle roles and permissions and those resources get listed automatically. Edit the files by hand, though, and keeping these dependencies intact is on you. Lose them, and `Custom::AccessControl` may get updated ahead of the other resources. Should that happen, `Custom::AccessControl` is working from stale metadata rather than the latest, and the changes you meant to make might never take effect.

### Setting Access Permissions

To learn how to set `Custom::AccessControl` permissions, refer to [Permissions Metadata for Resource Definitions](permissions-metadata-for-resource-definitions.md).

## Improve Security with a Custom Domain Name

### Improve Security with a Custom Domain Name

You can tighten security on connections to the Cloud Canvas APIs by mandating a floor for the Transport Layer Security (TLS) version and the cipher suites in use. The way to do that is to set up a custom domain name through Amazon API Gateway and run your TLS handshakes with Cloud Canvas APIs over service URLs built on that custom domain.

### Create a Custom Domain Name

If you'd rather watch these steps, there's a video walkthrough at [How do I define a custom domain name for my Amazon API Gateway API?]

**To create a custom domain name in API Gateway**

1. Register an internet domain name.

You have the option of registering an internet domain through [Amazon Route 53] or via any third-party domain registrar you prefer. For an API's custom domain name you may use either a subdomain or the root domain of a registered internet domain.

1. Request or import an SSL/TLS certificate.

Either request a fresh SSL/TLS certificate from AWS Certificate Manager (ACM) or bring an existing one into ACM. For more information, see [Get Certificates Ready in AWS Certificate Manager].

1. Use the API Gateway console to create an edge-optimized custom domain name.

Pick **Edge-optimized** as the endpoint type, settle on the TLS version you want, and then point it at the ACM certificate you just requested. For more information, see [How to Create an Edge-Optimized Custom Domain Name].
![[Choose edge-optimized when creating a custom domain name using the API Gateway console]]

1. Create or update your DNS provider's resource record.

Once the custom domain name exists, you can review its specifics by selecting the domain name in the API Gateway console. Pay attention to the API Gateway domain name field, the default API endpoint, which comes in the form *name*.cloudfront.net. Then add or revise a resource record at your DNS provider so your custom domain name points to that default API endpoint. Skip this mapping and API requests aimed at the custom domain name will never arrive at API Gateway.

### Create New Cloud Canvas Stacks Using the Custom Domain Name

Follow the steps below to build new project and deployment stacks that use your custom domain name.

**To create new project and deployment stacks**

1. To route every service URL in your Cloud Canvas project through the custom domain name, hand the `custom-domain-name` argument to the CLI command that creates a new project stack.

Here's a sample command.

```
   lmbr_aws project create --stack-name SampleProject --region us-east-1 --custom-domain-name example.com
   ```

Once that new project stack exists, you can spin up any number of deployments with the usual CLI commands and no further tweaks. Each `ServiceApi` resource created inside the project and deployment stacks gets its own unique base path beneath the custom domain name, mapped onto the real API stage. A base path takes the form {region}.{stage}.{rest_api_id}. Every one of these mappings is visible in the API Gateway console.
![[Find API mappings in the API Gateway console]]

1. Verify local mappings files.

Whatever service URLs your project and deployment stacks produce come in the form `https://{custom_domain_name}/{region}.{stage}.{rest-api-id}` and the same shows up in your local mappings files (`deploymentName.server.awsLogicalMappings.json`, `deploymentName.player.awsLogicalMappings.json`, and `user-settings.json`).

To confirm the local mapping files are right, hunt for your service API's URL. When the feature has been turned on correctly, that service API URL will carry the custom domain name.

From there, clients can use these custom service URLs for their requests.

### Update Existing Cloud Canvas Stacks Using the Custom Domain Name

Migrating your existing project and deployment stacks onto the custom domain name takes manual steps and leaves the stacks open to the danger of a rollback failure. Updating the custom domain name does spawn new versions of the custom resource handlers, yet those versions won't actually process events, since custom resources stay pinned by default to the code version that created them. For more information, see [Versioning of Custom Resources](cloud-canvas-cgf-adding-aws-resources-versioning.md).

When you have to, the steps below let you break a custom resource free from the code version it was created with.

**To update your existing project and deployment stacks**

1. Update your existing project stack using the `project update` command and the `custom-domain-name` argument.

```
   lmbr_aws project update --custom-domain-name example.com
   ```

1. Set the `CustomResourceVersion` in your project template.

1. Open the AWS Lambda console and find the custom resource handler for `ServiceApi` resources, which has a name like `SampleProject-CRH-CoreResourceTypes-Custom_ServiceApi`. Make a note of the new Lambda version number after the update.
![[Find the latest version number of the custom resource]]

1. Edit the definition of `ServiceApi` resource in `dev\Gems\CloudGemFramework\v1\ResourceManager\resource_manager\templates\project-template.json`. Add the metadata field and specify the custom resource version number.

```
      "ServiceApi": {
          "Metadata": {
              "CloudCanvas": {
                  "CustomResourceVersion": "2"
              }
          },
          "Properties": {
              ...
          },
          "Type": "Custom::ServiceApi",
          "DependsOn": [
              "CoreResourceTypes"
          ]
      }
      ```

1. Run the project stack update once more with the same CLI command from step 1, again passing the `custom-domain-name` argument. This time the named version of the Lambda functions handles the resources, and the custom domain name feeds the generated service URLs.

A different route would have been to set `CustomResourceVersion` to `$LATEST` in the template before the first project stack update, leaving you with a single update. That approach is **not recommended** anywhere a failed stack update can't be tolerated. Choosing `$LATEST` brings back the unsafe behavior of older Lumberyard releases, where the newest Lambda code version handles custom resource instance events.

1. Update your deployment stacks using the normal CLI commands without any additional change.

1. Refresh the resource templates inside each enabled cloud gem. A `ServiceApi` resource may be declared in any of these gems, so check the definition in `resource-template.json` under every gem and give it the same custom resource version number you used for the project `ServiceApi` resource. The same treatment applies to any custom resource in your project or deployment stacks that consumes service URLs directly, like `CrossGemCommunicationInterfaceResolver` (declared in `dev\Gems\CloudGemFramework\v1\ResourceManager\resource_manager\config.py`). Locate the custom resource handlers in the AWS Lambda console and stamp `CustomResourceVersion` onto the resource definitions.

1. Update your deployment stacks a second time after the templates have changed, re-processing the resources with the chosen version of the Lambda functions.

To skip updating the deployment stacks twice as well, you can set `CustomResourceVersion` to `$LATEST` in the templates ahead of the update, but that practice is **not recommended** anywhere a failed stack update can't be tolerated.

1. Verify local mappings files.

Whatever service URLs your project and deployment stacks produce come in the form ` which likewise shows up in your local mappings files (`deploymentName.server.awsLogicalMappings.json`, `deploymentName.player.awsLogicalMappings.json`, and `user-settings.json`).

To confirm the local mapping files are right, hunt for your service API's URL. When the feature has been turned on correctly, that service API URL will carry the custom domain name.

Clients are then free to put these custom service URLs to work for their requests.

## Cloud Canvas Software Engineering Guide

### Cloud Canvas Software Engineering Guide

What follows is a deep dive into Cloud Canvas Resource Manager and the cloud gem framework.

**Topics**
+ [Resource Manager in Depth](cloud-canvas-resource-manager-in-depth.md)
+ [Cloud Gem Framework](cloud-canvas-cloud-gem-framework-intro.md)

## Testing Different Mappings

### Testing Different Mappings

When you want to exercise your client against several Cloud Canvas resource deployments, you can export the mappings either from Cloud Canvas Resource Manager or with the `lmbr_aws` command line.

**Note**
Beginning with Lumberyard 1.11, the player game client and the game server each get their own exported mappings, so it's clear which resources each one can see.

**To export mappings from Cloud Canvas Resource Manager**
+ Within Resource Manager, take either of these routes:
  + Left-click a deployment, then choose **Export Mapping** in the main window.
  + Right-click a deployment's name in the list and pick **Export Mapping** from the context menu.

Both routes appear in the image below.
![[Export Mapping]]

**To export a mapping from the command line**
+ Run the command below, substituting your deployment's name for *<name>*.

```
  lmbr_aws mappings update --deployment <name>
  ```

For the deployment you named, the mapping files land in the `\dev\<project_name\Config` directory under the names `<deployment_name>.player.awsLogicalMappings.json` and `<deployment_name>.server.awsLogicalMappings.json`.

**Tip**
Exporting mappings from the command line is handy because it lets you script your testing or development.

### Selecting a Deployment with a PC Launcher

With one or more mappings exported, you get to pick which mapping a game launcher uses, for instance the one located at `dev\Bin64vcNNN\CloudGemSamplesLauncher.exe`.

To tell the launcher which deployment to run against, supply the `cc_override_resource_map` command line option, as shown here.

```
CloudGemSamplesLauncher.exe -cc_override_resource_map Config\dev.player.awsLogicalMappings.json
```

Whatever you pass to the `cc_override_resource_map` parameter names the mapping file you'd like to use.

When only a single mapping file has been exported to the launcher, the launcher just uses that one by default. Export several, though, and you have to name one through the `cc_override_resource_map` parameter. Leave it unspecified after exporting multiple mappings and the launcher reports an error and loads no mapping at all.
