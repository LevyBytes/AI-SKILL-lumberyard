# Testing Different Mappings: Testing Different Mappings, Selecting a Deployment with a PC Launcher

<a id="source-testing-different-mappings"></a> <a id="source-testing-different-mappings-1"></a> <a id="source-selecting-a-deployment-with-a-pc-launcher"></a>

When you want to exercise your client against several Cloud Canvas resource deployments, you can export the mappings either from Cloud Canvas Resource Manager or with the `lmbr_aws` command line.

**Note**
Beginning with Lumberyard 1.11, the player game client and the game server each get their own exported mappings, so it's clear which resources each one can see.

**To export mappings from Cloud Canvas Resource Manager**
+ Within Resource Manager, take either of these routes:
  + Left-click a deployment, then choose **Export Mapping** in the main window.
  + Right-click a deployment's name in the list and pick **Export Mapping** from the context menu.

Both routes appear in the image below.
Illustration: Export Mapping ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-testing-different-mappings.md)).

**To export a mapping from the command line**
+ Run the command below, substituting your deployment's name for *&lt;name&gt;*.

```
  lmbr_aws mappings update --deployment <name>
```

For the deployment you named, the mapping files land in the `\dev\<project_name\Config` directory under the names `<deployment_name>.player.awsLogicalMappings.json` and `<deployment_name>.server.awsLogicalMappings.json`.

**Tip**
Exporting mappings from the command line is handy because it lets you script your testing or development.

### Selecting a Deployment with a PC Launcher

With one or more mappings exported, you get to pick which mapping a game launcher uses, for instance the one located at `dev\Bin64vcNNN\CloudGemSamplesLauncher.exe`.

To tell the launcher which deployment to run against, supply the `cc_override_resource_map` command line option, as shown here.

```
CloudGemSamplesLauncher.exe -cc_override_resource_map Config\dev.player.awsLogicalMappings.json
```

Whatever you pass to the `cc_override_resource_map` parameter names the mapping file you'd like to use.

When only a single mapping file has been exported to the launcher, the launcher just uses that one by default. Export several, though, and you have to name one through the `cc_override_resource_map` parameter. Leave it unspecified after exporting multiple mappings and the launcher reports an error and loads no mapping at all.
