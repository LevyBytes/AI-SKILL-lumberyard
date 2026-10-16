# Running AWS API Jobs Using the Cloud Gem Framework



```
   #include <CloudGemFramework/AwsApiRequestJob.h>
   
   #pragma warning(disable: 4355) // <future> includes ppltasks.h which throws a C4355 warning: 'this' used in base member initializer list
   #include <aws/lambda/LambdaClient.h>
   #include <aws/lambda/model/InvokeRequest.h>
   #include <aws/lambda/model/InvokeResult.h>
   #include <aws/core/utils/Outcome.h>
   #include <aws/core/utils/memory/stl/AWSStringStream.h>
   #pragma warning(default: 4355)
```

1. Run an AWS API job using code along the lines below. Another option is to derive from the job class (such as `LambdaInvokeRequestJob` here) and supply overrides for the `OnSuccess` and `OnFailure` methods.

```
   using LambdaInvokeRequestJob = AWS_API_REQUEST_JOB(Lambda, Invoke);
   
   auto job = LambdaInvokeRequestJob::Create(
       [](LambdaInvokeRequestJob* job) // OnSuccess handler - runs on job thread
       {
           Aws::IOStream& stream = job->result.GetPayload();
           std::istreambuf_iterator<AZStd::string::value_type> eos;
           AZStd::string content = AZStd::string{std::istreambuf_iterator<AZStd::string::value_type>(stream),eos};
           AZ_Printf("Example", "Got response %s", content.c_str());
       },
       [](LambdaInvokeRequestJob* job) // OnError handler (optional) - runs on job thread
       {
           AZ_Printf("Example", "Was error %s", job->error.GetMessageA().c_str());
       }
   );
   
   AZStd::string content = "...";
   
   std::shared_ptr<Aws::StringStream> stream = std::make_shared<Aws::StringStream>();
   *stream << content.c_str();
   
   job->request.SetFunctionName("...");
   job->request.SetBody(stream);
   job->Start();
```

1. When your project relies on the **Cloud Canvas Resource Manager**, fetch, per resource group, the AWS resource's logical resource ID alongside its physical resource ID. Those IDs steer your AWS API call to the right resource for the active deployment, which keeps your development, test, and shipped versions of a game from stepping on one another.

```
   #include <CloudCanvasCommon/CloudCanvasCommonBus.h>
    
   AZStd::string functionName;
   EBUS_EVENT_RESULT(functionName, CloudCanvasCommon::CloudCanvasCommonRequestBus, GetLogicalToPhysicalResourceMapping, "RESOURCE-GROUP.RESOURCE");
   
   job->request.SetFunctionName(functionName.c_str());
```

1. When your project relies on the **Cloud Canvas Resource Manager**, the AWS API call goes out under the player's AWS credentials, which come from the anonymous Amazon Cognito Identitypool that Cloud Canvas sets up for your project. If you aren't using **Cloud Canvas Resource Manager**, or you'd rather use other credentials, code like the following lets you override the default configuration.

```
   #include <aws/core/auth/AWSCredentialsProvider.h>
   
   LambdaInvokeRequestJob::Config config(LambdaInvokeRequestJob::GetDefaultConfig());
   const char* accessKey = "...";
   const char* secretKey = "...";
   config.credentialsProvider = std::make_shared<Aws::Auth::SimpleAWSCredentialsProvider>(accessKey, secretKey);
   config.requestTimeoutMs = 20000;
   
   auto job = LambdaInvokeRequestJob::Create(
       ..., // OnSuccess handler
       ..., // OnError handler
       &config
   );
```

Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
