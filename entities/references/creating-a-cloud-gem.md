# Creating A Cloud Gem, Making Http Requests Using The Cloud Gem Framework, Cloud Gem Framework Service Api

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating a Cloud Gem; Making HTTP Requests Using the Cloud Gem Framework; Cloud Gem Framework Service API.

## Creating a Cloud Gem

### Creating a Cloud Gem

Bundled with Lumberyard are several cloud gems, among them leaderboards and dynamic content distribution, that deliver complete services. Putting these gems to work in your own games takes very little effort. Since the entire source for each of these cloud gems ships alongside Lumberyard, you are free to tailor them or treat them as worked examples while building cloud gems of your own.

Building your own cloud gems lets you wrap up self-contained bundles of custom, cloud-connected behavior that enrich your game. Cloud gems tap the strength of AWS, inherit the AWS and Lumberyard security model, and can talk to each other to deliver a smooth gaming experience.

Spinning up your own cloud gem is simple with the `lmbr_aws cloud-gem create` command.

**Prerequisites**

1. Make sure the Cloud Gem Framework gem is turned on for your project. Take one of these routes:
   + Turn on the **Cloud Gem Framework** gem through [Enabling Gems](gems-system-using-project-configurator.md).

OR
   + Out of the `\dev\Tools\LmbrSetup\Win` directory, run the command below. Swap *<projectname>* for your project's name.

```
     lmbr gems enable <projectname> CloudGemFramework
     ```

1. Verify that your project's Cloud Gem Framework resources line up with the newest release of the Cloud Gem Framework gem. From a command prompt window in the `\dev` directory, run this command:

```
   lmbr_aws project update-framework-version
   ```

1. Should your cloud gem rely on the [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md), pick one of these:
   + Within [Running Lumberyard Setup Assistant](lumberyard-launcher-using.md), select **Compile the game code**

OR
   + Out of a command prompt window in the `\dev\Tools\LmbrSetup\Win` directory, run the command below:

```
     lmbr capabilities enable compilegame
     ```

**To create a cloud gem**
+ Out of the `\dev` directory, run the `lmbr_aws cloud-gem create` command. The syntax is as follows:

```
  lmbr_aws cloud-gem create --gem {gem-name} --initial-content {content-option} --enable
  ```

Here is what each syntax option means.
  + `--gem {gem-name}` – Names the cloud gem.
  + `--initial-content {content-option}` – Picks the starter content placed in the cloud gem. The available content options are listed in [cloud-gem create](cloud-canvas-command-line.md#cloud-canvas-command-line-cloud-gem-create).
  + `--enable` – Turns the cloud gem on within your project.

**Example**
The command below makes a cloud gem named `MyCloudGem`, switches it on in the current project, and equips it with Amazon API Gateway and AWS Lambda function resources.

```
  lmbr_aws cloud-gem create --gem MyCloudGem --initial-content api-lambda --enable
  ```

**Results of the Command**
Based on whichever value you pass to the `--initial-content` option, the `cloud-gem create` command can take care of a good portion of the early cloud gem code on your behalf. Picking the `api-lambda` parameter, for instance, lays down these resources on your machine:
  + A `\dev\Gems\{gem-name}\vN\ gem.json` file declaring a dependency on the Cloud Gem Framework.
  + A `\dev\Gems\{gem-name}\vN\AWS` directory holding the following:
    + A `lambda-code` directory carrying skeleton `ServiceLambda` API code. `ServiceLambda` is an AWS Lambda function that carries out your cloud gem's behavior.
    + A `swagger.json` file laying out the cloud gem's API. The [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md) topic covers the `swagger.json` file in more depth.
    + A [resource-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) file that lays out the cloud gem's starting resources. For the `api-lambda` case, the `resource-template.json` file calls out the following:
      + `ServiceApi`, `ServiceLambda`, and `ServiceLambdaConfiguration` resources.
      + An output carrying the service API URL.
      + An `AccessControl` resource set up the way [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md) describes.
**Note**
A handful of gems still carry a stale `cgp-resource-code` directory.
  +  A `\dev\Gems\{gem-name}\vN\Code\` directory whose skeleton code was generated automatically out of the `swagger.json` file. Inside the `Code` directory you will find generated [Using the Waf Build System](waf-intro.md) files plus these subdirectories:
    + `\AWS\ServiceAPI\` – Holds `{gem-name}ClientComponent.h` and `{gem-name}ClientComponent.cpp` files. Build on the skeleton code in those files to write a Lumberyard component for firing the cloud gem's service API operations from C++ or Lua.
    + `\Include\{gem-name}\` – Holds a `{gem-name}Bus.h` [EBus](ebus-intro.md)  file.
    + `\Source\` – Holds skeleton component, gem module, and system component files.
    + `\Tests\` – Holds a skeleton `{gem-name}Test.cpp` file

### Developing your Cloud Gem

Having run the `lmbr_aws cloud-gem create` command, you can carry your cloud gem further by doing the following:
+ Drop the resource definitions your cloud gem needs into the `resource-template.json` file. Within Cloud Canvas **Resource Manager**, choose **Upload all resources** to build and deploy the AWS resources spelled out in your `resource-template.json` file.
+ Bring the cloud gem's behavior to life by writing code into the `lambda-code` directory.
+ Extend the `swagger.json` file with paths and operations that surface your cloud gem's capabilities. The [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md) topic has more on this.
+ Lean on Lumberyard components, [EBus](ebus-intro.md), and other features to build out game-client behavior for the gem. Drop the code into the cloud gem's `\dev\Gems\<gem-name>\vN\Code` directory. The generated service API client gives you a way into the functionality housed in the cloud gem's `ServiceLambda` Lambda function.

## Making HTTP Requests Using the Cloud Gem Framework

### Making HTTP Requests Using the Cloud Gem Framework

****

| --- |
| Both the Cloud Gem Framework and these docs are preview material and may still change. |

C++ classes and EBus interfaces for running HTTP requests through the `AZ::Job` system come with the Cloud Gem Framework Gem. With this capability, your game client can pull data over HTTP from a public API such as Twitter or from a custom one. As an example, your game might fire HTTP requests at Twitter to find out who is tweeting about it.

**To enable your game code to make HTTP requests**

1. Open the [Project Configurator](configurator-intro.md) and, for your project, turn on the **Cloud Canvas Common** plus the **Cloud Gem Framework** gems.

1. In Lumberyard Editor, open **Entity Inspector** and choose **Add Component**.

1. Out of the **Cloud Gem Framework** section, attach the **HttpClientComponent** to an entity in your scene.

1. Fire HTTP requests from your game code through one of these approaches:
   + Attach a Lua script component to your entity and add code modeled on the sample below.

```
     local url = "
     local http_method = "GET"
     local json_body = "{}"
     HttpClientComponentRequestBus.Event.MakeHttpRequest(self.entityId, url, http_method, json_body)
     ```
   + From C++, lean on Lumberyard's [EBus](ebus-intro.md), as the sample below shows.

```
     AZStd::string url = "
     AZStd::string httpMethod = "GET"
     AZStd::string jsonBody= "{}"
     EBUS_EVENT(HttpClientComponentRequestBus, MakeHttpRequest, url, httpMethod, jsonBody);
     ```
   + From C++, reach for `HttpRequestJob`, as the sample below shows.

```
     AZStd::string url = "
     AZStd::string httpMethod = "GET"
     AZStd::string jsonBody= "{}"

auto job = aznew HttpRequestJob(true, ServiceJob::GetDefaultConfig(),
                 [this](int responseCode, AZStd::string content)
                 {
                     // handle success
                 },
                 [this](int responseCode)
                 {
                     // handle failure
                 }
             );
     job->SetUrl(url.c_str());
     job->SetHttpMethod(httpMethod );
     job->SetJsonBody(jsonBody.c_str());
     job->Start();
     ```

### Getting HTTP Responses Using Script

For your script to receive an HTTP request's reply, give its class an `HttpClientComponentNotificationBus`, like the sample below.

```
function httpClientUsageExample:OnActivate()
    self.notificationHandler = HttpClientComponentNotificationBus.Connect(self, self.entityId);
end
```

After that, your script class has to supply the `HttpClientComponentNotificationBus` functions `OnHttpRequestSuccess` `and OnHttpRequestFailure`, as the sample below shows.

```
function myscript:OnHttpRequestSuccess(responseCode, responseBody)
    Debug.Log("HTTP RESPONSE -- " .. responseCode);
    Debug.Log("HTTP BODY -- " .. responseBody);
end

function myscript:OnHttpRequestFailure(errorCode)
    Debug.Log("HTTP Error-- " .. errorCode);
end
```

### Getting HTTP Responses Using C++

Receiving these notifications in C++ means writing a component derived from `HttpClientComponentNotificationBus::Handler`. That class has to supply `OnHttpRequestSuccess` and `OnHttpRequestFailure` and belongs on the same entity that carries the `HttpClientComponent` in your level.

## Cloud Gem Framework Service API

### Cloud Gem Framework Service API

****

| --- |
| This documentation is early-stage and may still change. |

**Topics**
+ [Cloud Gem Swagger API Descriptions](#cloud-canvas-cgf-service-api-swagger-descriptions)
+ [Resources](cloud-canvas-cgf-service-api-resources.md)
+ [Operations](cloud-canvas-cgf-service-api-operations.md)
+ [Security](cloud-canvas-cgf-service-api-security.md)
+ [Cloud Gem Framework Extension Object](cloud-canvas-cgf-service-api-cgf-extension-object.md)
+ [Cross-Gem Communication](cloud-canvas-cgf-service-api-cross-gem-communication.md)
+ [Game Clients](cloud-canvas-cgf-service-api-game-clients.md)
+ [Generated Game Client Code Example](cloud-canvas-cgf-service-api-generated-game-client-code-example.md)
+ [Calling a Game API](cloud-canvas-cgf-service-api-calling-apis.md)
+ [Publishing Your API](cloud-canvas-cgf-service-api-publishing-api-gateway.md)

Services that set up and run a game's operation are delivered by Lumberyard cloud gems. [AWS Lambda] function resources are what implement those services. Both the game and the tools reach the services by way of [Amazon API Gateway]. The code you supply executes inside a Lambda function. API Gateway governs access to the service, caches results that are requested often, and backs request throttling.

How the Cloud Gem Framework service API works with the game client, the Cloud Gem Portal, AWS Lambda, and API Gateway is laid out in the diagram below.

### Cloud Gem Swagger API Descriptions

API operations are how the Lumberyard game engine and tools talk to your cloud gem service. The cloud gem's `/dev/Gems/<gem-name>/AWS/swagger.json` file spells out these APIs. That file lays out the input and output data for every operation the service can carry out. Built on the [swagger API definition format] — an open source framework for RESTful API operations — is the `swagger.json` file.

A sample `swagger.json` file follows.

```
{
    "swagger": "2.0",
    "info": {
        "version": "1.0.0",
        "title": "$RestApiResourceName$",
        "description": "API for the $ResourceGroupName$ service ($DeploymentName$ deployment)."
   },
    "schemes": [
        "https"
    ],
    "consumes": [
        "application/json"
    ],
    "produces": [
        "application/json"
    ],
    "x-amazon-cloud-canvas-lambda-dispatch": {
        "lambda": "$ServiceLambdaArn$"
    },
    "paths": {
        "/service/status": {
            "x-amazon-cloud-canvas-lambda-dispatch": {
                "module": "service_status"
            },
            "get": {
                "operationId": "get_service_status",
                "description": "Returns the service's status. Useful for testing connectivity.",
                "responses": {
                    "200": {
                        "description": "A successful service status response.",
                        "schema": {
                            "$ref": "#/definitions/ServiceStatus"
                        }
                    }
                }
            }
        },
        "/admin/messages": {
            "post": {
                "description": "Add a message to the message table",
                "parameters": [
                    {
                        "name": "msg",
                        "in": "body",
                        "required": true,
                        "schema": {
                            "$ref": "#/definitions/MessageData"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "Unique ID for this new message",
                        "schema": {
                            "$ref": "#/definitions/DetailedMessageData"
                        }
                    }
                }
            },
            "get": {
                "description": "Get the list of N messages starting at a given index and filter with all, active, expired or planned",
                "parameters": [
                    {
                        "description": "The index number of the page to fetch first.  Example: 0",
                        "name": "index",
                        "in": "query",
                        "required": true,
                        "type": "integer"
                    },
                    {
                        "description": "The maximum number of messages to fetch.  Example: 1000",
                        "name": "count",
                        "in": "query",
                        "required": true,
                        "type": "integer"
                    },
                    {
                        "description": "Options available here are 'active', 'planned', 'expired'.  Example: active",
                        "name": "filter",
                        "in": "query",
                        "required": true,
                        "type": "string"
                    }
                ],
                "responses": {
                    "200": {
                        "description": "The list of detailed messages ",
                        "schema": {
                            "$ref": "#/definitions/DetailedMessageList"
                        }
                    }
                }
            }
        },
        "/admin/messages/{msg_id}": {
            "delete": {
                "description": "Delete an existing message",
                "parameters": [
                    {
                        "name": "msg_id",
                        "description": "The message id to edit.",
                        "in": "path",
                        "required": true,
                        "type": "string"
                    }
                ],
                "responses": {
                    "200": {
                        "description": "Status of the deletion",
                        "schema": {
                            "format": "string"
                        }
                    }
                }
            },
            "put": {
                "description": "Edit an existing message",
                "parameters": [
                    {
                        "name": "msg_id",
                        "description": "The message id to edit.",
                        "in": "path",
                        "required": true,
                        "type": "string"
                    },
                    {
                        "name": "msg",
                        "in": "body",
                        "description": "The new localized message body.",
                        "required": true,
                        "schema": {
                            "$ref": "#/definitions/MessageData"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "Status of the addition",
                        "schema": {
                            "format": "string"
                        }
                    }
                }
            }
        },
        "/player/messages": {
            "get": {
                "description": "Get the list of messages scheduled for a given time and language",
                "parameters": [
                    {
                        "name": "time",
                        "description": "The player's local time.  Example: Jul 18 2017 13:43",
                        "in": "query",
                        "type": "string"
                    },
                    {
                        "name": "lang",
                        "description": "The ISO 639-1 language code. Example: en",
                        "in": "query",
                        "type": "string"
                    }
                ],
                "responses": {
                    "200": {
                        "description": "The list of messages for that time and language. If no time or lang is provided ti falls back to UTC Eng",
                        "schema": {
                            "$ref": "#/definitions/MessageList"
                        }
                    }
                }
            }
        }
    },
    "definitions": {
        "ServiceStatus": {
            "type": "object",
            "properties": {
                "status": {
                    "type": "string"
                }
            },
            "required": [
                "status"
            ]
        },
        "MessageData": {
            "type": "object",
            "properties": {
                "message": {
                    "description": "Required - The localized message of the day text.",
                    "type": "string"
                },
                "priority": {
                    "description": "The priority in which to view the message.  0 has the highest priority.",
                    "type": "integer"
                },
                "startTime": {
                    "description": "The date time in which to start displaying the message.  Example: Jul 18 2017 00:00",
                    "type": "string"
                },
                "endTime": {
                    "description": "The date time in which to stop displaying the message.  Example: Jul 19 2017 16:00",
                    "type": "string"
                }
            },
            "required": [
                "message"
            ]
        },
        "DetailedMessageData": {
            "type": "object",
            "properties": {
                "UniqueMsgID": {
                    "description": "The unique message id.",
                    "type": "string"
                },
                "message": {
                    "description": "The localized message body.",
                    "type": "string"
                },
                "priority": {
                    "description": "The priority in which to view the message.  0 has the highest priority.",
                    "type": "integer"
                },
                "startTime": {
                    "description": "The date time in which to start displaying the message.  Example: Jul 18 2017 00:00",
                    "type": "string"
                },
                "endTime": {
                    "description": "The date time in which to stop displaying the message.  Example: Jul 19 2017 16:00",
                    "type": "string"
                }
            }
        },
        "MessageList": {
            "type": "object",
            "properties": {
                "list": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/MessageData"
                    }
                }
            }
        },
        "DetailedMessageList": {
            "type": "object",
            "properties": {
                "list": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/DetailedMessageData"
                    }
                }
            }
        }
    }
}
```

Lumberyard engine components that run service APIs for the game are generated by Cloud Canvas out of these API descriptions. On top of that, the descriptions drive the configuration of [API Gateway] so it works with your service.
