# Adding Support for New AWS:: and Custom:: Types: Adding Support for New AWS:: and Custom:: Types

<a id="source-adding-support-for-new-aws-and-custom-types"></a> <a id="source-adding-support-for-new-aws-and-custom-types-1"></a>

Creating a `Custom::` type and creating an `AWS::` type take nearly the same steps. What sets them apart is that a custom type has to run a Lambda function whenever an instance is created, updated, or deleted. So a custom type must supply values for `LambdaConfiguration` (and optionally for `LambdaTimeout`) plus `HandlerFunction`. An AWS type only needs to call a Lambda function when it can't derive its ARN through plain string substitution of the values in the `ArnFormat` field. That's why, for the bulk of AWS types, you can leave the `LambdaConfiguration`, `LambdaTimeout`, and `HandlerFunction` fields out of the template altogether.

**To add an `AWS::` resource type**

1. Should your gem lack a `project-template.json` file in its `AWS` directory, create one with the structure below:

```
   {
       "Resources": {
       }
   }
```

1. Within your `project-template.json` file, add a new resource of type `Custom::ResourceTypes`. Give it properties matching the [Resource Type Specification](resource-type-specification/overview.md). A single `Custom::ResourceTypes` entry can hold multiple resource definitions.

1. To attach a resource definition carrying the `AWS::`-prefixed typename, take one of these paths:
   + When the ARN can be derived easily from the region, account ID, and resource name fields, put the matching formatting pattern in the `ArnFormat` field.
   + When the ARN can't be derived easily from the region, account ID, and resource name fields, carry out the steps below:

1. Set up a uniquely named *lambda-directory-name* directory for your gem like this:

`AWS\project-code\lambda-code\lambda-directory-name\resource_types`

1. Inside your `Resources` block, add a resource keyed by a custom *&lt;lambda-resource-name&gt;* name. Build the *&lt;lambda-resource-definition&gt;* body per the [Resource Type Specification](resource-type-specification/overview.md).

1. Swap the *lambda-directory-name* in the definition for the *lambda-directory-name* you set up.

1. Put the `LambdaConfiguration` field (and optionally the `LambdaTimeout` field) into the top-level `Properties` section of your resource definition. Swap *&lt;lambda-resource-name&gt;* for your *&lt;lambda-resource-name&gt;* in the *&lt;lambda-configuration&gt;* block.

1. Write a Lambda function whose job is to hand back the ARN of a resource of your type. Drop the Lambda function into your gem's `AWS\project-code\lambda-code\lambda-directory-name\resource_types` directory.

1. Attach an `ArnFunction` field to your resource definition as a dictionary. Inside that dictionary, include the following:
      + Set the `Function` field to the handler name in `Module.Function` form.
      + Should your function need to reach any AWS services, add a `PolicyStatement` field and populate it with the required policy statements.

1. Supply any pertinent display information or links through the `DisplayInfo` field.

1. Add a resource of your `AWS::`-prefixed type into your `resource-template.json` file.

**To add a `Custom::` resource type**

1. Should your gem not yet hold a `project-template.json` file in its AWS directory, create one with the structure below:

```
   {
       "Resources": {
       }
   }
```

1. Within your `project-template.json` file, add a new resource of type `Custom::ResourceTypes`. Give it properties matching the [Resource Type Specification](resource-type-specification/overview.md). A single `Custom::ResourceTypes` entry can hold multiple resource definitions.

1. Set up a uniquely named *lambda-directory-name* directory for your gem like this:

`AWS\project-code\lambda-code\lambda-directory-name\resource_types`

1. Inside your `Resources` block, add a resource keyed by a custom *&lt;lambda-resource-name&gt;* name. Build the *&lt;lambda-resource-definition&gt;* body per the [Resource Type Specification](resource-type-specification/overview.md).

1. Swap the *lambda-directory-name* in the definition for the *lambda-directory-name* you set up.

1. Put the `LambdaConfiguration` field (and optionally the `LambdaTimeout` field) into the top-level `Properties` section of your resource definition. Swap *&lt;lambda-resource-name&gt;* for your *&lt;lambda-resource-name&gt;* in the *&lt;lambda-configuration&gt;* block.

1. To attach a resource definition carrying your own `Custom::`-prefixed type name, carry out the steps below:

1. Declare any role metadata or restrictions for the type through the `PermissionMetadata` field.

1. Point at your service API by way of the `ServiceApi` field.

1. Author a Lambda function that handles `Create`, `Update`, and `Delete` events for the custom resource. Drop the code into your `AWS\project-code\lambda-code\lambda-foldername\resource_types` directory.

1. Attach a `HandlerFunction` field to your resource definition as a dictionary. Inside that dictionary, include the following:
      + Set the `Function` field to the handler name in `Module.Function` form.
      + Should your function need to reach any AWS services, add a `PolicyStatement` field and populate it with the required policy statements.

1. When the ARN can be derived easily from the region, account ID, and resource name fields, set the formatting pattern as the `ArnFormat` field.

1. When the ARN can't be derived easily from the region, account ID, and resource name fields, carry out the steps below:

1. Write a Lambda function tasked with returning the ARN of a resource of your type. Drop the Lambda function into your gem's `AWS\project-code\lambda-code\lambda-directory-name\resource_types` directory. You can reuse the same file as your main handler and simply name the function differently (for example, `arn_handler`.)

1. Attach an `ArnFunction` field to your resource definition as a dictionary. Inside that dictionary, include the following:
         + Set the `Function` field to the handler name in `Module.Function` form.
         + Should your function need to reach any AWS services, add a `PolicyStatement` field and populate it with the required policy statements.

1. Supply any pertinent display information or links through the `DisplayInfo` field.

1. Add a resource of your `Custom::`-prefixed type into your `resource-template.json` file.
