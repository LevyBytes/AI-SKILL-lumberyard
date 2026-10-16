# Improve Security with a Custom Domain Name: Update Existing Cloud Canvas Stacks Using the Custom Domain Name

<a id="source-update-existing-cloud-canvas-stacks-using-the-custom-domain-name"></a>

Migrating your existing project and deployment stacks onto the custom domain name takes manual steps and leaves the stacks open to the danger of a rollback failure. Updating the custom domain name does spawn new versions of the custom resource handlers, yet those versions won't actually process events, since custom resources stay pinned by default to the code version that created them. For more information, see [Versioning of Custom Resources](../framework/versioning-of-custom-resources/version-coercion.md).

When you have to, the steps below let you break a custom resource free from the code version it was created with.

**To update your existing project and deployment stacks**

1. Update your existing project stack using the `project update` command and the `custom-domain-name` argument.

```
   lmbr_aws project update --custom-domain-name example.com
```

1. Set the `CustomResourceVersion` in your project template.

1. Open the AWS Lambda console and find the custom resource handler for `ServiceApi` resources, which has a name like `SampleProject-CRH-CoreResourceTypes-Custom_ServiceApi`. Make a note of the new Lambda version number after the update.
Illustration: Find the latest version number of the custom resource ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setup-custom-domain-name.md)).

1. Edit the definition of `ServiceApi` resource in `dev\Gems\CloudGemFramework\v1\ResourceManager\resource_manager\templates\project-template.json`. Add the metadata field and specify the custom resource version number.

```
      "ServiceApi": {
          "Metadata": {
              "CloudCanvas": {
                  "CustomResourceVersion": "2"
              }
          },
          "Properties": {
              ...
          },
          "Type": "Custom::ServiceApi",
          "DependsOn": [
              "CoreResourceTypes"
          ]
      }
```


1. Run the project stack update once more with the same CLI command from step 1, again passing the `custom-domain-name` argument. This time the named version of the Lambda functions handles the resources, and the custom domain name feeds the generated service URLs.

A different route would have been to set `CustomResourceVersion` to `$LATEST` in the template before the first project stack update, leaving you with a single update. That approach is **not recommended** anywhere a failed stack update can't be tolerated. Choosing `$LATEST` brings back the unsafe behavior of older Lumberyard releases, where the newest Lambda code version handles custom resource instance events.

1. Update your deployment stacks using the normal CLI commands without any additional change.

1. Refresh the resource templates inside each enabled cloud gem. A `ServiceApi` resource may be declared in any of these gems, so check the definition in `resource-template.json` under every gem and give it the same custom resource version number you used for the project `ServiceApi` resource. The same treatment applies to any custom resource in your project or deployment stacks that consumes service URLs directly, like `CrossGemCommunicationInterfaceResolver` (declared in `dev\Gems\CloudGemFramework\v1\ResourceManager\resource_manager\config.py`). Locate the custom resource handlers in the AWS Lambda console and stamp `CustomResourceVersion` onto the resource definitions.

1. Update your deployment stacks a second time after the templates have changed, re-processing the resources with the chosen version of the Lambda functions.

To skip updating the deployment stacks twice as well, you can set `CustomResourceVersion` to `$LATEST` in the templates ahead of the update, but that practice is **not recommended** anywhere a failed stack update can't be tolerated.

1. Verify local mappings files.

Whatever service URLs your project and deployment stacks produce come in the form ` which likewise shows up in your local mappings files (`deploymentName.server.awsLogicalMappings.json`, `deploymentName.player.awsLogicalMappings.json`, and `user-settings.json`).

To confirm the local mapping files are right, hunt for your service API's URL. When the feature has been turned on correctly, that service API URL will carry the custom domain name.

Clients are then free to put these custom service URLs to work for their requests.


Prerequisites: [owning command, object or section context](create-a-custom-domain-name.md).
