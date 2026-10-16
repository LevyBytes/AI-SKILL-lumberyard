# Lambda Language Support in the Cloud Gem Framework



```
   [ … ]
       "Resources": {
           "AccessControl": {
               "DependsOn": [
                   "PythonLambda",
                   "JavaJarLambda",
                   "DotnetLambda",
                   "GoLambda",
                   "NodeLambda"
               ], 
               "Properties": {
                   "ConfigurationBucket": {
                       "Ref": "ConfigurationBucket"
                   }, 
                   "ConfigurationKey": {
                       "Ref": "ConfigurationKey"
                   }, 
                   "ServiceToken": {
                       "Ref": "ProjectResourceHandler"
                   }
               }, 
               "Type": "Custom::AccessControl"
           },
   [ … ]
   "DotnetLambda": {
       "Properties": {
           "Code": {
               "S3Bucket": {
                   "Fn::GetAtt": [
                       "DotnetLambdaConfiguration",
                       "ConfigurationBucket"
                   ]
               },
               "S3Key": {
                   "Fn::GetAtt": [
                       "DotnetLambdaConfiguration",
                       "ConfigurationKey"
                   ]
               }
           },
           "Handler": "DotnetLambda::DotnetLambda.Function::FunctionHandler",
           "Role": {
               "Fn::GetAtt": [
                   "DotnetLambdaConfiguration",
                   "Role"
               ]
           },
           "Environment": {
               "Variables": {
                   "Fn::GetAtt": [
                       "DotnetLambdaConfiguration",
                       "CCSettings"
                   ]
               }
           },
           "Runtime": {
               "Fn::GetAtt": [
                   "DotnetLambdaConfiguration",
                   "Runtime"
               ]
           }
       },
       "Type": "AWS::Lambda::Function"
   },
   "DotnetLambdaConfiguration": {
       "Properties": {
           "ConfigurationBucket": {
               "Ref": "ConfigurationBucket"
           },
           "ConfigurationKey": {
               "Ref": "ConfigurationKey"
           },
           "FunctionName": "DotnetLambda",
           "Runtime": "dotnetcore1.0",
           "ServiceToken": {
               "Ref": "ProjectResourceHandler"
           }
       },
       "Type": "Custom::LambdaConfiguration"
   },
   [ … ]
```


Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
