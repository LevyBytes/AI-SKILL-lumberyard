# Freeing Up AWS Resources: AWS Lambda, Amazon API Gateway, Amazon S3, Getting a List of Bucket Names

<a id="source-aws-lambda"></a> <a id="source-amazon-api-gateway"></a> <a id="source-amazon-s3"></a> <a id="source-getting-a-list-of-bucket-names"></a>

List your AWS Lambda functions with the command below.

```
aws lambda list-functions
```

The syntax below removes a Lambda function.

```
aws lambda delete-function --function-name function_name
```

Because the deletion syntax needs only the function name, build a script by filtering the `list-functions` JSON output on `FunctionName`. On Windows, the syntax below pipes the `list-functions` output through `findstr` and sends the result to a text file.

```
aws lambda list-functions | findstr /C:FunctionName >lambdafns.txt
```

That produces a file resembling this:

```
            "FunctionName": "CloudGemSamples-CGSamplesDep-Clo-ServiceLambda-hash",
            "FunctionName": "CloudGemSamples-AH-CoreResourceTypes-AWS_SQS_Queue",
            "FunctionName": "CloudGemSamples-AH-CoreResourceTypes-Custom_ServiceApi",
            "FunctionName": "CloudGemSamples-CRH-CoreResourceTypes-Custom_Helper",
            "FunctionName": "CloudGemSamples-CRH-CoreResourceTypes-Custom_Interfac-hash",
            "FunctionName": "CloudGemSamples-CGSamplesDep-PackageVoiceLines-hash",
```

As before, apply find-and-replace operations to convert the file into a deletion script, like the example below.

```
aws lambda delete-function --function-name CloudGemSamples-CGSamplesDep13-Clo-ServiceLambda-hash
aws lambda delete-function --function-name CloudGemSamples-AH-CoreResourceTypes-AWS_SQS_Queue
aws lambda delete-function --function-name CloudGemSamples-AH-CoreResourceTypes-Custom_ServiceApi
aws lambda delete-function --function-name CloudGemSamples-CRH-CoreResourceTypes-Custom_Helper
aws lambda delete-function --function-name CloudGemSamples-CRH-CoreResourceTypes-Custom_Interfac-hash
aws lambda delete-function --function-name CloudGemSamples-CGSamplesDep13-PackageVoiceLines-hash
```

For further detail on the AWS Lambda CLI commands, refer to [lambda].

### Amazon API Gateway

Removing a REST API from API Gateway requires you to give the ID of that REST API.

```
aws apigateway delete-rest-api --rest-api-id rest_api_id
```

Use the `get-rest-apis` command to enumerate the APIs in API Gateway.

```
aws apigateway get-rest-apis
```

On Windows, filter the `get-rest-apis` output by ID as shown below.

```
aws apigateway get-rest-apis | findstr /C:id >gatewayapis.txt
```

For further detail on the API Gateway CLI commands, refer to [apigateway].

### Amazon S3

With Amazon S3, empty buckets can be **deleted**, while non-empty buckets must be **removed**.

**Note**
These commands apply only to unversioned buckets. By default Amazon S3 buckets are unversioned. For details, see [Using Versioning] in the *Amazon Simple Storage Service Developer Guide*.

#### Getting a List of Bucket Names

Pull up a roster of your S3 bucket names with the command below.

```
aws s3api list-buckets --query Buckets[].Name 
```


Prerequisites: [owning command, object or section context](the-cloud-canvas-cleanup-tool.md).
