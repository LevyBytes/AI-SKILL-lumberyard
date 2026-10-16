# Running AWS API Jobs Using the Cloud Gem Framework: Running AWS API Jobs Using the Cloud Gem Framework

<a id="source-running-aws-api-jobs-using-the-cloud-gem-framework"></a> <a id="source-running-aws-api-jobs-using-the-cloud-gem-framework-1"></a>

****

| --- |
| The Cloud Gem Framework and this documentation are in preview release and are subject to change. |

Through C++ classes supplied by the Cloud Gem Framework Gem, you can run any C++ AWS API call by way of the Lumberyard job execution system. That lets the operation run on background threads under the job system's management.

**To use AWS API Jobs in your project**

1. Within [Creating Lumberyard projects](../../../projects/creating-lumberyard-projects.md), turn on the **Cloud Canvas Common** and **Cloud Gem Framework** gems for your project.

1. Placing the code that uses AWS inside a gem is what we recommend, though it isn't mandatory. If you do go the gem route, make the **Cloud Gem Framework** and **Cloud Canvas Common** gems dependencies of your gem by inserting the following into your gem's `gem.json` file.

```
   "Dependencies": [
       {
           "Uuid" : "6fc787a982184217a5a553ca24676cfa",
           "VersionConstraints": [ "~>0.1" ],
           "_comment": "CloudGemFramework"
       },
       {
           "Uuid" : "102e23cf4c4c4b748585edbce2bbdc65",
           "VersionConstraints": [
               "~>0.1"
           ],
           "_comment": "CloudCanvasCommon"
       }
   ],
```

1. Activate your gem for your project.

1. Make the changes below in your gem or game project's `.wscript` file:

1. To the list of includes, add:

```
      bld.Path('Code/SDKs/AWSNativeSDK/include')
```


1. To the list of used static libraries, add `CloudGemFrameworkStaticLibrary`.

1. Add `AWS_CPP_SDK_CORE` plus whichever other AWS API dynamic libraries you need. For the available aliases such as `AWS_CPP_SDK_LAMBDA` and the rest of the library names, see the `dev\_WAF_\3rd_party\aws_native_sdk_shared.json` file.

1. For operating systems other than Windows, add the security libraries, as in the `.wscript` file for a gem below.

```
      SUBFOLDERS = []
      
      def build(bld):
      
          import lumberyard_sdks
      
          bld.DefineGem(
              includes = [bld.Path('Code/SDKs/AWSNativeSDK/include')],
              file_list = ['cloudcanvassample.waf_files'],
              use = ['CloudGemFrameworkStaticLibrary'],
              uselib = ['AWS_CPP_SDK_CORE', 'AWS_CPP_SDK_LAMBDA'],
              darwin_lib = ['curl'],
              linux_lib = ['curl'],
              ios_lib = ['curl'],
              appletv_lib = ['curl'],
              
              ios_framework = [ 'security' ],
              appletv_framework = [ 'security' ]
          )
      
          bld.recurse(SUBFOLDERS)
```


1. Pull in the `CloudGemFramework\AwsApiJob.h` header along with the AWS SDK headers an API call requires, as shown below:
