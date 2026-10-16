# Cross\-Gem Communication: Cross\-Gem Communication, Cross-Gem Communication, Defining an Interface

<a id="source-cross-gem-communication"></a> <a id="source-cross-gem-communication-1"></a> <a id="source-defining-an-interface"></a>

Through the cross-communication feature, cloud gems can hand their API operations to one another and draw on each other's backend services. For instance, Lumberyard's [Player Account Cloud Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account.md) offers a banned-player service that the [Leaderboard Cloud Gem](../../cloud-gems/leaderboard-cloud-gem.md) leans on to curb fraudulent scores. Cloud gem cross-communication can also fan out a single event so that several gems hear about it.

Pulling off cross-gem communication means defining, implementing, and consuming a [Cloud Gem Framework Service API](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api.md) web service interface.

**Topics**
+ [Defining an Interface](defining-an-interface.md)
+ [Implementing an Interface](implementing-an-interface.md)
+ [Using an Interface](using-an-interface.md)

### Defining an Interface

Declaring a Cloud Gem Framework service interface is done by writing a `interface-name_interface-version.json` file in the swagger API definition format (otherwise known as the [OpenAPI Specification]). That file then goes into the `lumberyard_version\dev\Gems\gem-name\AWS\api-definition` directory. A Lumberyard example sits at the `lumberyard_version\dev\Gems\CloudGemPlayerAccount\AWS\api-definition\banplayer_1_0_0.json` file.

The interface's complete name takes the shape `gem-name_interface-name_interface-version`. Three parts make up the `interface-version` number. It abides by the [Semantic Versioning 2.0.0] standard, except an underscore (`_`) stands in for the period (`.`). Whenever your interface definition shifts, raise its version number per that standard.

As the directory service maps the interface endpoints that are available onto client requests for endpoints, the interface version is factored in. That allows clients built against an older minor version of an interface to call its newer minor versions.

Laying out paths, operations, and data formats for the interface follows the swagger specification exactly as any other swagger definition would.
