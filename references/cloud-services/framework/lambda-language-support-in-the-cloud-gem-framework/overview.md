# Lambda Language Support in the Cloud Gem Framework: Lambda Language Support in the Cloud Gem Framework

<a id="source-lambda-language-support-in-the-cloud-gem-framework"></a> <a id="source-lambda-language-support-in-the-cloud-gem-framework-1"></a>

Lambda deployment packages whose functions are written in Node.js, Python 3.7 or newer, Java, Go, or the .NET framework are all supported by Lumberyard.

**To add a non-Python Lambda function to a cloud gem**

1. Insert a fresh Lambda function and Lambda configuration into the `Resources` block of your `resource_template.json` file.

The sample below gives the entries for the .NET Lambda function found in the `resource_template.json` file of the AWS Lambda Language Demo cloud gem.
