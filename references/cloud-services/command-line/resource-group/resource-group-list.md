# resource-group list: resource-group list

<a id="source-resource-group-list"></a>

Shows every resource group present in the local deployment template and in the deployment currently selected in AWS.

On top of the [Common Arguments](../common-arguments.md), the `resource-group list` command recognizes the following argument:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Names the deployment whose resource groups should be listed. Omit it and the default deployment is used.

Example output:

```
Name            Status           Reason                                                                           Timestamp          Id
--------------  ---------------  -------------------------------------------------------------------------------  -----------------  --------------------------------------------------------------------------------------------------------------------------------------------------
AnotherResourceGroup  CREATE_PENDING   Resource is defined in the local deployment template but does not exist in AWS.
HelloWorld      CREATE_COMPLETE                                                                                   03/04/16 18:42:57  arn:aws:cloudformation:us-east-2:<ACCOUNTID>:stack/foo-hw-Development-ZDLXUB7FKR94-HelloWorld-WSGZ15EUWX52/9b909d20-e238-11e5-a98d-50fae987c09a
```


Prerequisites: [common arguments and configuration](../common-arguments.md).
