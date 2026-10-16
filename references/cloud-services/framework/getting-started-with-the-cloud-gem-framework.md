# Getting Started with the Cloud Gem Framework: Getting Started with the Cloud Gem Framework, Cloud Gems, Cloud Gem Framework

<a id="source-getting-started-with-the-cloud-gem-framework"></a> <a id="source-getting-started-with-the-cloud-gem-framework-1"></a> <a id="source-cloud-gems"></a> <a id="source-cloud-gem-framework"></a>

With Lumberyard cloud gems, adding cloud-connected behavior to your games becomes straightforward. You can either rely on the cloud gems that ship with Lumberyard or build your own by way of Lumberyard's Cloud Gem Framework.

### Cloud Gems

A cloud gem is a Lumberyard gem that relies on [Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md) (CCRM) to declare the AWS resources behind its operation. CCRM supplies whatever infrastructure is required to build, set up, and reach AWS resources. By declaring resources and supplying the operations they need, a cloud gem delivers an entire game subsystem.

The AWS features cloud gems rely on are general purpose and run inside your own AWS account. They are not game-specific services that Amazon runs for you. Architecturally, cloud gems follow a [serverless] [microservice] design, leaning on [AWS Lambda] functions for compute and on [Amazon DynamoDB], [Amazon RDS], and [Amazon S3] for storing data. That said, any AWS service is fair game for a cloud gem.

Consider, for instance, a cloud gem that supplies a leaderboard backed by a DynamoDB table holding high scores. Such a gem might lean on an AWS Lambda function to check submitted scores and to strip out any fraudulent ones.

For that scenario, CCRM handles the following:
+ Builds the gem-defined DynamoDB table and Lambda function.
+ Lets the game client call the API to post a score.
+ Keeps the leaderboard honest by pruning fraudulent scores on its own.
+ Makes room for a UI through which an authorized staffer can strip fraudulent scores by hand.

### Cloud Gem Framework

A bundle of tooling and API operations that back the building and running of cloud gems is what the Cloud Gem Framework provides.

A top-level look at how the Cloud Gem Framework is put together appears in the diagram below.

The Cloud Gem Framework is built from these primary pieces:
+ [Cloud Gem Framework Service API](cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md) – Exposes a cloud gem's capabilities behind a secure interface.
+ [AWS API Jobs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-aws-api-jobs.md) – Wires the AWS API into Lumberyard's job execution systems (not illustrated).
+ [HTTP Request Job](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-http-requests.md) – A Lumberyard job that carries out HTTP requests (not illustrated).
