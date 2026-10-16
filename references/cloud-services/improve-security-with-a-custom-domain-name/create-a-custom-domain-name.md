# Improve Security with a Custom Domain Name

<a id="source-improve-security-with-a-custom-domain-name"></a> <a id="source-improve-security-with-a-custom-domain-name-1"></a> <a id="source-create-a-custom-domain-name"></a> <a id="source-create-new-cloud-canvas-stacks-using-the-custom-domain-name"></a>

You can tighten security on connections to the Cloud Canvas APIs by mandating a floor for the Transport Layer Security (TLS) version and the cipher suites in use. The way to do that is to set up a custom domain name through Amazon API Gateway and run your TLS handshakes with Cloud Canvas APIs over service URLs built on that custom domain.

### Create a Custom Domain Name

If you'd rather watch these steps, there's a video walkthrough at [How do I define a custom domain name for my Amazon API Gateway API?]

**To create a custom domain name in API Gateway**

1. Register an internet domain name.

You have the option of registering an internet domain through [Amazon Route 53] or via any third-party domain registrar you prefer. For an API's custom domain name you may use either a subdomain or the root domain of a registered internet domain.

1. Request or import an SSL/TLS certificate.

Either request a fresh SSL/TLS certificate from AWS Certificate Manager (ACM) or bring an existing one into ACM. For more information, see [Get Certificates Ready in AWS Certificate Manager].

1. Use the API Gateway console to create an edge-optimized custom domain name.

Pick **Edge-optimized** as the endpoint type, settle on the TLS version you want, and then point it at the ACM certificate you just requested. For more information, see [How to Create an Edge-Optimized Custom Domain Name].
Illustration: Choose edge-optimized when creating a custom domain name using the API Gateway console ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setup-custom-domain-name.md)).

1. Create or update your DNS provider's resource record.

Once the custom domain name exists, you can review its specifics by selecting the domain name in the API Gateway console. Pay attention to the API Gateway domain name field, the default API endpoint, which comes in the form *name*.cloudfront.net. Then add or revise a resource record at your DNS provider so your custom domain name points to that default API endpoint. Skip this mapping and API requests aimed at the custom domain name will never arrive at API Gateway.

### Create New Cloud Canvas Stacks Using the Custom Domain Name

Follow the steps below to build new project and deployment stacks that use your custom domain name.

**To create new project and deployment stacks**

1. To route every service URL in your Cloud Canvas project through the custom domain name, hand the `custom-domain-name` argument to the CLI command that creates a new project stack.

Here's a sample command.

```
   lmbr_aws project create --stack-name SampleProject --region us-east-1 --custom-domain-name example.com
```

Once that new project stack exists, you can spin up any number of deployments with the usual CLI commands and no further tweaks. Each `ServiceApi` resource created inside the project and deployment stacks gets its own unique base path beneath the custom domain name, mapped onto the real API stage. A base path takes the form {region}.{stage}.{rest_api_id}. Every one of these mappings is visible in the API Gateway console.
Illustration: Find API mappings in the API Gateway console ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setup-custom-domain-name.md)).

1. Verify local mappings files.

Whatever service URLs your project and deployment stacks produce come in the form `https://{custom_domain_name}/{region}.{stage}.{rest-api-id}` and the same shows up in your local mappings files (`deploymentName.server.awsLogicalMappings.json`, `deploymentName.player.awsLogicalMappings.json`, and `user-settings.json`).

To confirm the local mapping files are right, hunt for your service API's URL. When the feature has been turned on correctly, that service API URL will carry the custom domain name.

From there, clients can use these custom service URLs for their requests.
