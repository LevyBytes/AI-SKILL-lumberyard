# Initializing Cloud Canvas Resource Manager

<a id="source-initializing-cloud-canvas-resource-manager-working-with-json-files-understanding-cloud-canvas-resource-manager-viewing-the-cloud-canvas-progress-log-"></a> <a id="source-overview"></a> <a id="source-initializing-cloud-canvas-resource-manager"></a> <a id="source-initializing-cloud-canvas-resource-manager-1"></a>

Whenever you trigger an operation that needs an AWS account and none is yet linked to your Lumberyard project, the **Initialize Cloud Canvas Resource Manager** dialog appears to collect the details it needs.

Illustration: Initialize Cloud Canvas Resource Manager ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-initialize.md)).

**To initialize **Cloud Canvas Resource Manager****

1. When the prompt to initialize the **Cloud Canvas Resource Manager** appears, fill in the following:
   + For **Project stack name**, enter the name of an [AWS CloudFormation stack] you're about to create. That stack will hold the AWS resources **Cloud Canvas Resource Manager** uses for your project. Lumberyard defaults this to your project's name. The name you enter must not already belong to a stack in your AWS account for the region you pick.
   +  For **AWS Credentials**, choose from the available profiles or build a new one. With no [AWS profiles] yet present on your machine, a prompt appears requesting your AWS secret key together with your AWS access key. You can edit an existing profile here too.

Using Lumberyard with AWS means supplying administrative credentials for your AWS account, either directly or by way of an AWS profile. To learn how to get those credentials from AWS, see the [Tutorial: Getting Started with Cloud Canvas](tutorial-getting-started-with-cloud-canvas/prerequisites.md).
   +  For **AWS region**, name the AWS data center that will house your resources. Pick a region that covers every AWS service your game relies on. The region also has to carry the Amazon Cognito service, which Lumberyard depends on for establishing player identity, plus AWS CloudFormation, the service Lumberyard turns to for building and maintaining resources. For more on what different regions offer, see [AWS Regions and Endpoints].

1. Click **Create** to begin the initialization. The [**Project stack**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md) node becomes selected in the navigation tree, and the [**Progress log**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-progress-log.md) in the detail pane tracks how the initialization is coming along.
