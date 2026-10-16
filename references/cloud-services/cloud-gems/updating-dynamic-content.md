# Updating Dynamic Content

<a id="source-updating-dynamic-content-defect-reporter-cloud-gem"></a> <a id="source-overview"></a> <a id="source-updating-dynamic-content"></a> <a id="source-updating-dynamic-content-1"></a> <a id="source-updating-dynamic-content-with-lmbr_aws"></a> <a id="source-dynamic-content-versioning"></a> <a id="source-enabling-dynamic-content-versioning"></a> <a id="source-suspending-versioning"></a>

You have two routes for updating dynamic content: the Dynamic Content Manager interface or the `lmbr_aws` CLI, both of which upload fresh manifest content. Turning on dynamic content versioning is something we suggest, since it lets you pre-stage and time the rollout of new versions so players keep access to earlier versions while new content uploads. Versioning likewise lets you roll back to an earlier version without needing to upload that previous content all over again.

### Updating Dynamic Content with lmbr_aws

Run the command below to carry out dynamic content updates.

```
lmbr_aws dynamic-content upload-manifest-content --manifest-path <manifest name> --staging-status <PUBLIC|PRIVATE|WINDOW>
```
+ *&lt;manifest name&gt;* – Gives the name of the manifest file within the `manifests` directory (for instance, `DynamicContentTest.json`).
+ *<PUBLIC|PRIVATE|WINDOW>* – (Optional) Pass PUBLIC to push the content out right away. Pass WINDOW together with `--start-date` and `--end-date` to define the span over which the content stays publicly available. The default is PRIVATE.

**Note**
To learn how to upload content from the Lumberyard interface, see [Using Dynamic Content Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md) and [Managing Dynamic Content Packages](managing-dynamic-content-packages.md).

### Dynamic Content Versioning

Dynamic content versioning lets you pre-stage and time the release of fresh dynamic content versions. You don't have to version your content, but switching it on brings the benefits below:
+ While new content uploads, players keep their ability to download earlier versions of your dynamic content, with availability unaffected. With versioning off, clients hit errors during the window when packages in the S3 bucket are mid-update, right up until the update finishes.
+ Developers gain a fast way to roll dynamic content back to an earlier version. With versioning off, developers have to re-upload the older content, which hurts both availability and how fast they can respond.

**Important**
As you plan your versioning approach, keep in mind that standard S3 pricing is charged on every version of an object.

**Note**
The Cloud Gem Portal (CGP) has no support yet for dynamic content versioning. After enabling the feature, you'll have to manage each version's staging status through CLI commands. Dynamic Content Manager remains operational, though, and you can still use that GUI tool for handling your local manifests or uploading content.

From time to time you may wish to remove outdated versions with the supplied CLI commands, or set custom lifecycle management rules on the content bucket. Be aware, however, that a version which has been cleared can no longer be rolled back to.

For more on lifecycle management rules, consult [Object lifecycle management] in the Amazon S3 Developer Guide.

### Enabling dynamic content versioning

Versioning of dynamic content is optional. Using it means turning it on by attaching a tag to the deployment.

**To enable versioning on a new deployment**
Build the deployment with versioning already turned on, as the following CLI command shows:

```
lmbr_aws deployment create --deployment <deployment_name> --tags content-versioning
```

**To enable versioning on an existing deployment**

1. Attach the `content-versioning` tag to the deployment.

```
   lmbr_aws deployment tags --add content-versioning --deployment <deployment_name>
```

1. Refresh the deployment stack.

```
   lmbr_aws deployment update --deployment <deployment_name>
```

Once object versions are turned on, your existing dynamic content table entries get migrated over to the new **VersionedStagingSettingsTable** DynamoDB table as well.

Keep in mind that the dynamic content gem lets you upload content either with manifests or without them. Where manifests are used, those files get versioned too, and you can choose to set the staging status across every manifest content version. But if you bypass manifests and push a folder straight into the content bucket, you'll have to handle each `.pak` version's staging status one at a time.

### Suspending versioning

Suspend dynamic content versioning with the `suspend-versioning` CLI command. The arguments this command accepts are detailed in [dynamic-content suspend-versioning](using-the-dynamic-content-command-line/dynamic-content-set-staging-status.md).

Note that suspending versioning won't turn the versioned S3 bucket back into an unversioned one. Existing objects stay as they are after the suspension, but the S3 bucket quits piling up new versions of the same object.

To start versioning again, follow the [Enabling dynamic content versioning](updating-dynamic-content.md) steps for an existing deployment.
