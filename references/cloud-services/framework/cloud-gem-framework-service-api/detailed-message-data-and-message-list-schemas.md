# Cloud Gem Framework Service API: DetailedMessageData and message-list schemas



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

Prerequisites: [owning section or bus context](cloud-gem-swagger-api-descriptions.md), [complete section setup and conditions](cloud-gem-swagger-api-descriptions.md), [example component: Swagger document metadata, dispatch and service status path](swagger-document-metadata-dispatch-and-service-status-path.md), [example component: Admin messages POST and GET operations](admin-messages-post-and-get-operations.md), [example component: Admin message ID DELETE and PUT operations](admin-message-id-delete-and-put-operations.md), [example component: Player messages GET operation](player-messages-get-operation.md), [example component: ServiceStatus and MessageData schemas](service-status-and-message-data-schemas.md), [example declaration and setup](cloud-gem-swagger-api-descriptions.md).

Merge this complete JSON object into the `definitions` object of the owning Swagger document; resolve `$ref` entries against that document’s definitions.
