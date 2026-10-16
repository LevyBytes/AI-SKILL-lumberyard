# Creating a Cloud Gem

<a id="source-creating-a-cloud-gem-making-http-requests-using-the-cloud-gem-framework-cloud-gem-framework-service-api"></a> <a id="source-overview"></a> <a id="source-creating-a-cloud-gem"></a> <a id="source-creating-a-cloud-gem-1"></a>

Bundled with Lumberyard are several cloud gems, among them leaderboards and dynamic content distribution, that deliver complete services. Putting these gems to work in your own games takes very little effort. Since the entire source for each of these cloud gems ships alongside Lumberyard, you are free to tailor them or treat them as worked examples while building cloud gems of your own.

Building your own cloud gems lets you wrap up self-contained bundles of custom, cloud-connected behavior that enrich your game. Cloud gems tap the strength of AWS, inherit the AWS and Lumberyard security model, and can talk to each other to deliver a smooth gaming experience.

Spinning up your own cloud gem is simple with the `lmbr_aws cloud-gem create` command.

**Prerequisites**

1. Make sure the Cloud Gem Framework gem is turned on for your project. Take one of these routes:
   + Turn on the **Cloud Gem Framework** gem through [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).

OR
   + Out of the `\dev\Tools\LmbrSetup\Win` directory, run the command below. Swap *&lt;projectname&gt;* for your project's name.

```
     lmbr gems enable <projectname> CloudGemFramework
```


1. Verify that your project's Cloud Gem Framework resources line up with the newest release of the Cloud Gem Framework gem. From a command prompt window in the `\dev` directory, run this command:

```
   lmbr_aws project update-framework-version
```

1. Should your cloud gem rely on the [Cloud Gem Framework Service API](../cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md), pick one of these:
   + Within [Running Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md), select **Compile the game code**

OR
   + Out of a command prompt window in the `\dev\Tools\LmbrSetup\Win` directory, run the command below:

```
     lmbr capabilities enable compilegame
```


**To create a cloud gem**
+ Out of the `\dev` directory, run the `lmbr_aws cloud-gem create` command. The syntax is as follows:

```
  lmbr_aws cloud-gem create --gem {gem-name} --initial-content {content-option} --enable
```

Here is what each syntax option means.
  + `--gem {gem-name}` – Names the cloud gem.
  + `--initial-content {content-option}` – Picks the starter content placed in the cloud gem. The available content options are listed in [cloud-gem create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-cloud-gem-create).
  + `--enable` – Turns the cloud gem on within your project.

**Example**
The command below makes a cloud gem named `MyCloudGem`, switches it on in the current project, and equips it with Amazon API Gateway and AWS Lambda function resources.

```
  lmbr_aws cloud-gem create --gem MyCloudGem --initial-content api-lambda --enable
```

**Results of the Command**
Based on whichever value you pass to the `--initial-content` option, the `cloud-gem create` command can take care of a good portion of the early cloud gem code on your behalf. Picking the `api-lambda` parameter, for instance, lays down these resources on your machine:
  + A `\dev\Gems\{gem-name}\vN\ gem.json` file declaring a dependency on the Cloud Gem Framework.
  + A `\dev\Gems\{gem-name}\vN\AWS` directory holding the following:
    + A `lambda-code` directory carrying skeleton `ServiceLambda` API code. `ServiceLambda` is an AWS Lambda function that carries out your cloud gem's behavior.
    + A `swagger.json` file laying out the cloud gem's API. The [Cloud Gem Framework Service API](../cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md) topic covers the `swagger.json` file in more depth.
    + A [resource-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) file that lays out the cloud gem's starting resources. For the `api-lambda` case, the `resource-template.json` file calls out the following:
      + `ServiceApi`, `ServiceLambda`, and `ServiceLambdaConfiguration` resources.
      + An output carrying the service API URL.
      + An `AccessControl` resource set up the way [Controlling Access to Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md) describes.
**Note**
A handful of gems still carry a stale `cgp-resource-code` directory.
  +  A `\dev\Gems\{gem-name}\vN\Code\` directory whose skeleton code was generated automatically out of the `swagger.json` file. Inside the `Code` directory you will find generated [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md) files plus these subdirectories:
    + `\AWS\ServiceAPI\` – Holds `{gem-name}ClientComponent.h` and `{gem-name}ClientComponent.cpp` files. Build on the skeleton code in those files to write a Lumberyard component for firing the cloud gem's service API operations from C++ or Lua.
    + `\Include\{gem-name}\` – Holds a `{gem-name}Bus.h` [EBus](../../../engine-apis/reflection-and-serialization/behavior-context/enums.md)  file.
    + `\Source\` – Holds skeleton component, gem module, and system component files.
    + `\Tests\` – Holds a skeleton `{gem-name}Test.cpp` file
