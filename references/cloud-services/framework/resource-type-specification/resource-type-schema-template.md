# Resource Type Specification



```
{
    "Resources": {
        "<resource-name>": {
            "Type": "Custom::ResourceTypes",
            "Properties": {
                "ServiceToken": {
                    "Fn::GetAtt": [
                        "ProjectResourceHandler",
                        "Arn"
                    ]
                },
                "LambdaConfiguration": <lambda-configuration>,
                "LambdaTimeout": <seconds>,
                "Definitions": {
                    <definition>,
                    <definition>,
                    ...
                }
            }
        },
        "<lambda-resource-name>": <lambda-resource-definition>
    }
}
 
<lambda-configuration> := {
    "Fn::GetAtt": {
        [ "<lambda-resource-name>", "ComposedLambdaConfiguration" ]
    }
}
 
<definition> := 
    "<type-name>": {
        "PermissionMetadata": {
            "RestrictActions": [ "<action>", "<action>", ... ],
            "DefaultRoleMappings": [
                <role-mapping>,
                <role-mapping>,
                ...
            ]
        },
        "ArnFormat": "<arn-format>",
        "ArnFunction": <lambda-function-spec>,
        "HandlerFunction": <lambda-function-spec>,
        "DisplayInfo": {
            "AWSConsoleUrls": [
                <console-url>
            ]
        }
    }
 
<console-url> := {
    "Label": "<label>",
    "Url": "<url>"
}
 
<lambda-function-spec> := {
    "Function": "<function-handler>",
    "HandlerPolicyStatement": [
        <policy>,
        <policy>,
        ...
    ],
}
 
<lambda-resource-definition> := {
    "Properties": {
        "ConfigurationBucket": {
            "Ref": "Configuration"
        },
        "ConfigurationKey": {
            "Ref": "ConfigurationKey"
        },
        "FunctionName": "<lambda-folder-name>",
        "Runtime": "python3.7",
        "ServiceToken": {
            "Fn::GetAtt": [
                "ProjectResourceHandler",
                "Arn"
            ]
        }
    },
    "Type": "Custom::LambdaConfiguration"
}
```

Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
