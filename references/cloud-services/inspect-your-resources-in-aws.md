# Inspect Your Resources in AWS: Inspect Your Resources in AWS

<a id="source-inspect-your-resources-in-aws"></a> <a id="source-inspect-your-resources-in-aws-1"></a>

This topic walks you through signing in to the AWS Management Console and using it to look over the AWS CloudFormation stacks you created.

**To sign in to the AWS Management Console as your IAM user**

1. Pull up the AWS account ID you got when you opened your AWS account. That account ID is what you'll sign in with as your *CloudCanvasAdmin* IAM user.

1. In a web browser, enter the following URL with your account ID:

```
    https://My_AWS_Account_ID.signin.aws.amazon.com/console/
```

So if your AWS account ID happened to be *1234-5678-9012*, your sign-in address would be `https://123456789012.signin.aws.amazon.com/console/`.

It's handy to bookmark your URL so you have it later on.
**Tip**
When bookmarking your account's sign-in page, type the sign-in URL into the bookmark entry by hand. Steer clear of your browser's bookmark feature, because redirects can hide the real sign-in URL.

1. Enter the *CloudCanvasAdmin* IAM user name that you created.

1. Enter the password for the user and choose **Sign In**.

That's it, you're signed in to the AWS Management Console.

**To inspect your resources in AWS**

1. Check that the AWS region shown at the top right of the console matches the one you chose when Cloud Canvas deployed its resources back in [Step 5](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md#cloud-canvas-tutorial-upload-resources-to-aws-and-create-a-deployment) of the tutorial. The US East (N. Virginia) Region is the one this tutorial uses.

1. Do one of the following:
   + In the **AWS services** search box, enter **CloudFormation**, and then click **CloudFormation**.
   + Expand **All services** and under **Management Tools**, click **CloudFormation**.

1. The **Stacks** page lays out each individual stack created for your cloud gems and your deployment.
Illustration: AWS CloudFormation stacks visible in the AWS Management Console. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial-inspect.md)).
**Note**
While a stack update operation is still running, the stack reads **UPDATE-IN-PROGRESS**; once it's done, the status reads **CREATE-COMPLETE**. Clicking the **Refresh** icon [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial-inspect.md) brings the status current.
