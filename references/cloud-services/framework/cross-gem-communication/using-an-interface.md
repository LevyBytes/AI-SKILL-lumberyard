# Cross\-Gem Communication: Using an Interface

<a id="source-using-an-interface"></a>

From within AWS Lambda functions, invoking the API operations your interface declares is a simple matter.

**To use an Interface in a Lambda function**

1. Name the interface in the [Custom::LambdaConfiguration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) resource definition's `Services` property, as the example below shows:

```
   "ServiceLambdaConfiguration": {
        "Type": "Custom::LambdaConfiguration",
        "Properties": {
              "Services": [
                   {
                       "InterfaceId": "ExampleGem_ExampleInterface_1_0_0",
                       "Optional": "False"
                   },
                   ...
              ],
              ...
        ",
        ...
   },
```

Whether the named interface has to be present is governed by the `Optional` property. When `Optional` is `False` and no gem supplies the named interface, the deployment fails.

1. Out of your Lambda function code, fetch a client for the service. Here is how:

1. Pull the interface's service URL with the `cgf_lambda_settings.get_service_url` function.

1. Hand that URL to the `cgf_service_client.for_url` function, as the example below shows:

```
   import cgf_service_client
   import cgf_lambda_settings
   import boto3
   interface_url = cgf_lambda_settings.get_service_url("ExampleGem_ExampleInterface_1_0_0")
   service_client = cgf_service_client.for_url(interface_url, verbose=True, session=boto3._get_default_session())
   result = service_client.navigate('aaa').GET();
```

Cloud Canvas sees to it that the Lambda function is permitted to call the service endpoints.

Prerequisites: [owning command, object or section context](defining-an-interface.md).
