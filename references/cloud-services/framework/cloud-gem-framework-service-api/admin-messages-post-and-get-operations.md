# Cloud Gem Framework Service API: Admin messages POST and GET operations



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

Prerequisites: [owning section or bus context](cloud-gem-swagger-api-descriptions.md), [complete section setup and conditions](cloud-gem-swagger-api-descriptions.md), [example component: Swagger document metadata, dispatch and service status path](swagger-document-metadata-dispatch-and-service-status-path.md), [example component: Admin message ID DELETE and PUT operations](admin-message-id-delete-and-put-operations.md), [example component: Player messages GET operation](player-messages-get-operation.md), [example component: ServiceStatus and MessageData schemas](service-status-and-message-data-schemas.md), [example component: DetailedMessageData and message-list schemas](detailed-message-data-and-message-list-schemas.md), [example declaration and setup](cloud-gem-swagger-api-descriptions.md).

Merge this complete JSON object into the `paths` object of the owning Swagger document; resolve `$ref` entries against that document’s definitions.
