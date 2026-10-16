# Cloud Gem Framework Service API: Player messages GET operation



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

Prerequisites: [owning section or bus context](cloud-gem-swagger-api-descriptions.md), [complete section setup and conditions](cloud-gem-swagger-api-descriptions.md), [example component: Swagger document metadata, dispatch and service status path](swagger-document-metadata-dispatch-and-service-status-path.md), [example component: Admin messages POST and GET operations](admin-messages-post-and-get-operations.md), [example component: Admin message ID DELETE and PUT operations](admin-message-id-delete-and-put-operations.md), [example component: ServiceStatus and MessageData schemas](service-status-and-message-data-schemas.md), [example component: DetailedMessageData and message-list schemas](detailed-message-data-and-message-list-schemas.md), [example declaration and setup](cloud-gem-swagger-api-descriptions.md).

Merge this complete JSON object into the `paths` object of the owning Swagger document; resolve `$ref` entries against that document’s definitions.
