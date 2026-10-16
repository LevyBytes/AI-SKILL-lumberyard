# Cloud Gem Framework Service API: Cloud Gem Framework Service API, Cloud Gem Swagger API Descriptions

<a id="source-cloud-gem-framework-service-api"></a> <a id="source-cloud-gem-framework-service-api-1"></a> <a id="source-cloud-gem-swagger-api-descriptions"></a>

****

| --- |
| This documentation is early-stage and may still change. |

**Topics**
+ [Cloud Gem Swagger API Descriptions](cloud-gem-swagger-api-descriptions.md)
+ [Resources](../../cloud-gems/communicating-to-clients-from-a-cloud-gem/resources.md)
+ [Operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-operations.md)
+ [Security](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-security.md)
+ [Cloud Gem Framework Extension Object](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cgf-extension-object.md)
+ [Cross-Gem Communication](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cross-gem-communication.md)
+ [Game Clients](../game-clients.md)
+ [Generated Game Client Code Example](../cloud-gem-message-of-the-day-service-api-generated-client/generated-game-client-code-example.md)
+ [Calling a Game API](../calling-a-game-api/calling-an-api-from-c.md)
+ [Publishing Your API](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-publishing-api-gateway.md)

Services that set up and run a game's operation are delivered by Lumberyard cloud gems. [AWS Lambda] function resources are what implement those services. Both the game and the tools reach the services by way of [Amazon API Gateway]. The code you supply executes inside a Lambda function. API Gateway governs access to the service, caches results that are requested often, and backs request throttling.

How the Cloud Gem Framework service API works with the game client, the Cloud Gem Portal, AWS Lambda, and API Gateway is laid out in the diagram below.

### Cloud Gem Swagger API Descriptions

API operations are how the Lumberyard game engine and tools talk to your cloud gem service. The cloud gem's `/dev/Gems/<gem-name>/AWS/swagger.json` file spells out these APIs. That file lays out the input and output data for every operation the service can carry out. Built on the [swagger API definition format] — an open source framework for RESTful API operations — is the `swagger.json` file.

A sample `swagger.json` file follows.
