# Permissions Metadata for Resource Definitions: Permissions Metadata for Resource Definitions, Properties, See Also

<a id="source-permissions-metadata-for-resource-definitions"></a> <a id="source-permissions-metadata-for-resource-definitions-1"></a> <a id="source-properties"></a> <a id="source-see-also"></a>

To decide what permissions a policy should hold, the `Custom::AccessControl` resource hunts for Cloud Canvas permissions metadata attached to resource definitions within resource group stacks. In the example that follows, metadata on the `Messages` resource lets the `SayHello` AWS Lambda function write items into an Amazon DynamoDB table, and metadata on the `SayHello` resource lets players call the `SayHello` Lambda function.

```
...
  
"Messages": {
    "Type": "AWS::DynamoDB::Table",
    "Properties": {
        "AttributeDefinitions": [
            {
                "AttributeName": "PlayerId",
                "AttributeType": "S"
            }
        ],
        "KeySchema": [
            {
                "AttributeName": "PlayerId",
                "KeyType": "HASH"
            }
        ],
        "ProvisionedThroughput": {
            "ReadCapacityUnits": { "Ref": "ReadCapacityUnits" },
            "WriteCapacityUnits": { "Ref": "WriteCapacityUnits" }
        }
    },
    "Metadata": {
        "CloudCanvas": {
            "Permissions": [
                {
                    "AbstractRole": "SayHello",
                    "Action": "dynamodb:PutItem"
                }
            ]
        }
    }
},
 
 
"SayHello": {
    "Type": "AWS::Lambda::Function",
    "Properties": {
        "Description": "Example of a function called by the game to write data into a DynamoDB table.",
        "Handler": "main.say_hello",
        "Role": { "Fn::GetAtt": [ "SayHelloConfiguration", "Role" ] },
        "Runtime": { "Fn::GetAtt": [ "SayHelloConfiguration", "Runtime" ] },
        "Code": {
            "S3Bucket": { "Fn::GetAtt": [ "SayHelloConfiguration", "ConfigurationBucket" ] },
            "S3Key": { "Fn::GetAtt": [ "SayHelloConfiguration", "ConfigurationKey" ] }
        }
    },
    "Metadata": {
        "CloudCanvas": {
            "Permissions": [
                {
                    "AbstractRole": "Player",
                    "Action": "lambda:InvokeFunction"
                }                       
            ]
        }
    }
},
  
...
```

The `lmbr_aws` command line tool is what you use to administer permissions metadata across the resource definitions inside a resource group's `resource-template.json` file. For more, see Permission Metadata Management.

### Properties

Every Cloud Canvas `Permission` metadata object may carry the following properties.

### See Also

For the wider picture on Cloud Canvas Resource Manager security, consult Understanding the Resource Manager Security System.
