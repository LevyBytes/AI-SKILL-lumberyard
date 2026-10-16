# Security: Security, Access Control, Service API Permissions

<a id="source-security"></a> <a id="source-security-1"></a> <a id="source-access-control"></a> <a id="source-service-api-permissions"></a>

Putting APIs out on the Internet means security has to be on your mind. The sound practice is to keep API access narrowed to only those who genuinely need it. Yet some APIs have to be reachable by the game client. Such APIs are open to any game player, and potentially to anyone at all on the Internet.

Across every API, weigh the following:
+ Lean on the access control mechanism covered in the next section to keep API access limited to those who require it.

+ Treat parameter values from the client as untrusted. Confirm the parameter values line up with what you expect before acting on them. Take care when folding parameter values into query strings bound for DynamoDB or other services. The [code injection] topic has more.

+ API Gateway [automatically protects] the systems behind it against distributed denial-of-service (DDoS) attacks, whether they arrive as counterfeit requests (Layer 7) or as SYN floods (Layer 3). That said, it offers no cover against rarer requests that stay under API Gateway's protective thresholds. Those stray requests can still weigh heavily on your operating costs through excessive I/O, or on game performance.

### Access Control

Setting up access control for a service API comes down to fixing three separate sets of permissions:

1. The `execute-api` operation, which API Gateway enforces.

1. The Lambda  function, which AWS Lambda enforces

1. Reaching the cloud gem resource, which the resource's own AWS service enforces (Amazon DynamoDB or Amazon S3, for example.)

For all three, you set up access through the [Cloud Canvas Resource Manager Security](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-rm-security.md) system. That means dropping `Permissions` metadata onto the `ServiceApi` and `ServiceLambda` resource definitions, plus onto the definitions of any resources the `ServiceLambda` code reaches. The diagram below illustrates this:

The permissions `ServiceApi` grants are covered fully in the next section. `ServiceApi` is given leave by `ServiceLambda` to invoke the Lambda function. Other resources hand `ServiceLambda` whatever permissions the Lambda function needs.

### Service API Permissions

Securing service API operations can be done one at a time. You might, for instance, hand out permission to post high scores to the game while reserving permission to delete fraudulent high scores for whoever runs operations.

Out of the box, only valid AWS IAM credentials may run operations. This rides on swagger [security requirement] and [security definitions] objects that get attached to each operation during [upload processing](cloud-gem-framework-extension-object.md), unless the swagger operation object already carries a security object. You can point API Gateway at other forms of security, or at none, by placing security objects in swagger object definitions inside your `swagger.json` file.

To hand out permission for running an operation, edit your `resource-template.json` file so it carries metadata on the `ServiceApi` resource definition, as the example below shows.

```
{
    "Resources": {
        ...
        "ServiceApi": {
            "Type": "Custom::ServiceApi", 
            "Properties": { ... },
            "Metadata": {
                "CloudCanvas": {
                    "Permissions": [
                        {
                            "AbstractRole": [ "ProjectOwner", "DeploymentOwner" ],
                            "Action": "execute-api:*",
                            "ResourceSuffix": "/*"
                        },
                        {
                            "AbstractRole": "Player",
                            "Action": "execute-api:Invoke",
                            "ResourceSuffix": "/*/POST/score/*"
                        },
                        {
                            "AbstractRole": "DevOps",
                            "Action": "execute-api:Invoke",
                            "ResourceSuffix": "/*/DELETE/score/*"
                        }
                    ]
                }
            }
        }
    ...
}
```

Who is allowed to call the API is settled by the `AbstractRole` property. Cloud Canvas comes with built-in `Player`, `ProjectOwner`, and `DeploymentOwner` roles. Add others as you need them. The `abstract` role named here is tied to a real AWS IAM role through metadata on the role definitions. The [Understanding the Resource Manager Security System](../understanding-the-resource-manager-security-system.md) topic has the details.

The Cloud Canvas Resource Manager access control draws on the `Action` and `ResourceSuffix` to build an AWS IAM policy document statement. That process is covered in [Statement Reference of IAM Policies for Executing API in API Gateway].

What a permission lets someone do is set by the `Action` property. To grant permissions to the `Player` abstract role, name the permission `execute-api:Invoke`. That lets the player invoke the API. To grant permissions to the `ProjectOwner` and `DeploymentOwner` abstract roles, name the permission `execute-api:*`. That confers leave to invoke the API and to manage the API's cache. For other roles, lean on your own needs to decide whether a role should be allowed to manage the cache, invoke the API, or do both.

The access control system works out the ARN of the API Gateway REST API resource the action can apply to. From the `Permission` metadata, the `ResourceSuffix` property supplies only the /`stage-name`/`HTTP-VERB`/`resources-path-specifier` portion of the ARN covered in [Statement Reference of IAM Policies for Executing API in API Gateway].

For `ServiceAPI`, the `stage-name` is always `api`. In the `ResourceSuffix` property value you may name either `/api/...` or `/*/...`. A `ResourceSuffix` value of `/api/*` or `/*` confers permissions for every operation on every path of the service API.
