# Creating a Cloud Gem: Developing your Cloud Gem

<a id="source-developing-your-cloud-gem"></a>

Having run the `lmbr_aws cloud-gem create` command, you can carry your cloud gem further by doing the following:
+ Drop the resource definitions your cloud gem needs into the `resource-template.json` file. Within Cloud Canvas **Resource Manager**, choose **Upload all resources** to build and deploy the AWS resources spelled out in your `resource-template.json` file.
+ Bring the cloud gem's behavior to life by writing code into the `lambda-code` directory.
+ Extend the `swagger.json` file with paths and operations that surface your cloud gem's capabilities. The [Cloud Gem Framework Service API](../cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md) topic has more on this.
+ Lean on Lumberyard components, [EBus](../../../engine-apis/reflection-and-serialization/behavior-context/enums.md), and other features to build out game-client behavior for the gem. Drop the code into the cloud gem's `\dev\Gems\<gem-name>\vN\Code` directory. The generated service API client gives you a way into the functionality housed in the cloud gem's `ServiceLambda` Lambda function.


Prerequisites: [owning section or bus context](overview.md).
