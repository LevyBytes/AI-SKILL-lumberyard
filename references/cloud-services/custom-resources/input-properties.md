# Custom Resources: Input Properties, Output Properties, Helper, Output, Helper Function, HelperFn::LowerCase

<a id="source-input-properties-3"></a> <a id="source-output-properties-3"></a> <a id="source-helper"></a> <a id="source-input-properties-4"></a> <a id="source-output"></a> <a id="source-helper-function"></a> <a id="source-helperfnlowercase"></a>

+ `ConfigurationBucket`

Required. Names the Amazon S3 bucket holding the configuration data.
+ `ConfigurationKey`

Required. The Amazon S3 object key prefix marking where configuration data for the resource group sits in the configuration bucket.
+ `FunctionName`

Required. The friendly name of the Lambda function resource being set up.
+ `Settings`

Optional. Values exposed to the Lambda function code.
+ `Runtime`

Required. Names the runtime the Lambda function uses.

### Output Properties
+ `ConfigurationBucket`

Names the Amazon S3 bucket holding the configuration data. This always equals the `ConfigurationBucket` input property.
+ `ConfigurationKey`

The Amazon S3 object key prefix marking where the named function's zipped code sits in the configuration bucket.
+ `Runtime`

The Lambda runtime the function runs on. This always equals the input `Runtime` property value.
+ `Role`

The ID of the Lambda function execution created for this function.

For how the `LambdaConfiguration` custom resource enables Lambda functions to take specified actions on particular project resources, refer to [Controlling Access to Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md).

### Helper

You place the `Custom::Helper` resource in templates to carry out small tasks akin to those handled by AWS CloudFormation's [Intrinsic Functions].

### Input Properties
+ `Input`

Hands the custom resource handler a JSON object to process.

### Output

What comes out is the processed form of the JSON object supplied through the `Input` property.

### Helper Function

These are the functions the `Helper` resource supports. The resource handler applies the function to the `Input` property value to derive its output.

#### HelperFn::LowerCase

Turns a string into lowercase.

Syntax

```
{ "HelperFn::LowerCase" : "converted-string-value" }
```

**Example**
In the example below, drawn from the `project-template.json` file, `HelperFn::LowerCase` lowercases a stack name.

```
{
    ...
    "Resources": {
    ...
        "Helper": {
            "Type": "Custom::Helper",
            "Properties": {
                "Input": {
                    "LowerCaseStackName": { "HelperFn::LowerCase": { "Ref": "AWS::StackName" } }
                },
                "ServiceToken": ...
            }
        },
    ...
            { "Fn::Join": [ "", [ "arn:aws:s3:::", { "Fn::GetAtt": [ "Helper", "LowerCaseStackName" ] }, "-*" ] ] }
    ...
}
```

Prerequisites: [owning section or bus context](cognito-identity-pool.md).
