# Working with JSON Files

<a id="source-working-with-json-files"></a> <a id="source-working-with-json-files-1"></a> <a id="source-resource-templatejson"></a> <a id="source-project-settingsjson"></a> <a id="source-project-templatejson"></a> <a id="source-deployment-templatejson"></a> <a id="source-deployment-access-templatejson"></a> <a id="source-user-settingsjson"></a>

A number of the nodes in the **Cloud Canvas Resource Manager** navigation pane stand for your project's JSON template or settings files. What those files hold is covered thoroughly in [Resource Definitions](resource-definitions/game-resource-definitions.md). Select one of these nodes in the navigation pane and the detail pane displays that file's contents. You're free to edit the file right inside the resource manager or to reach for an external editor; for more information, see [Editing Resource Manager Files](editing-resource-manager-files.md).

Within the navigation pane, certain template file nodes carry child nodes, each one standing for a single section of its parent's template file. Those child nodes make locating and editing the matching sections of the parent template file simpler. Whatever you change in a child node always gets written back to the matching section of the parent template file.

You'll find the following template inside each resource group under the **Resource Groups** node:

### resource-template.json

A **resource-template.json** node, along with a **lambda-function-code** child node, belongs to every resource group. The `resource-template.json` file lays out the group's resources; for more information, see [resource-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-resource-template). In the navigation pane, each node beneath **resource-template.json** stands for one of the resources declared in a section of the `resource-template.json` file.

These templates live under the **Administration (advanced)** node:

### project-settings.json

Project configuration data is held in the `project-settings.json` file. For more information, see [**project-settings.json**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-deployments.md#cloud-canvas-project-settings).

### project-template.json

The resources that **Cloud Canvas Resource Manager** itself uses are declared in the `project-template.json` file. For more information, see [project-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-project-template).

### deployment-template.json

For each of the project's resource groups, the `deployment-template.json` file lays out the AWS CloudFormation stack resources. For more information, see [deployment-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-template).

### deployment-access-template.json

The AWS CloudFormation stack resources that guard access to each deployment's resources are defined by the `deployment-access-template.json` file. For more information, see [deployment-access-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template) and [Controlling Access to Resources](controlling-access-to-resources.md).

### user-settings.json

User-specific settings live in the `user-settings.json` file. For more information, see [user-settings.json](working-with-json-files.md).
