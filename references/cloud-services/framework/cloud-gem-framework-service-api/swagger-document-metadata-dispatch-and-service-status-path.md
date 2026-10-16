# Cloud Gem Framework Service API: Swagger document metadata, dispatch and service status path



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

Prerequisites: [owning section or bus context](cloud-gem-swagger-api-descriptions.md), [complete section setup and conditions](cloud-gem-swagger-api-descriptions.md), [example component: Admin messages POST and GET operations](admin-messages-post-and-get-operations.md), [example component: Admin message ID DELETE and PUT operations](admin-message-id-delete-and-put-operations.md), [example component: Player messages GET operation](player-messages-get-operation.md), [example component: ServiceStatus and MessageData schemas](service-status-and-message-data-schemas.md), [example component: DetailedMessageData and message-list schemas](detailed-message-data-and-message-list-schemas.md), [example declaration and setup](cloud-gem-swagger-api-descriptions.md).
