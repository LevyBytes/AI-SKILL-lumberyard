# Cloud Gem Framework Service API: Admin message ID DELETE and PUT operations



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

Prerequisites: [owning section or bus context](cloud-gem-swagger-api-descriptions.md), [complete section setup and conditions](cloud-gem-swagger-api-descriptions.md), [example component: Swagger document metadata, dispatch and service status path](swagger-document-metadata-dispatch-and-service-status-path.md), [example component: Admin messages POST and GET operations](admin-messages-post-and-get-operations.md), [example component: Player messages GET operation](player-messages-get-operation.md), [example component: ServiceStatus and MessageData schemas](service-status-and-message-data-schemas.md), [example component: DetailedMessageData and message-list schemas](detailed-message-data-and-message-list-schemas.md), [example declaration and setup](cloud-gem-swagger-api-descriptions.md).

Merge this complete JSON object into the `paths` object of the owning Swagger document; resolve `$ref` entries against that document’s definitions.
