# Working with Resource Groups: Individual Resource Group Status, resource-template.json, lambda-function-code, project-code

<a id="source-individual-resource-group-status"></a> <a id="source-resource-templatejson"></a> <a id="source-lambda-function-code"></a> <a id="source-project-code"></a>

A resource group's status pane is where you manage that resource group.

Alongside **Add resource** and **Import resource**, a resource group's status pane offers these options:

**Upload Lambda code**
Pick this option to push Lambda function code without refreshing the whole project stack.

**Upload resources**
Once you've created one or more resource definitions, click **Upload resources** to begin building those resources in AWS. Resource creation follows the local resource definitions you set up with the **Add resource** option.

As the update runs, the resources whose **Pending** status reads **Create** shift to a **Status** of **Create complete**.

**Remove resource group **
Click **Remove resource group** to drop the selected resource group from your local configuration.

To erase the actual resources from AWS, use the **Delete resources** option covered in the next section.
Removing a resource group does not wipe its configuration data off the local disk. As long as that data remains on disk, you can bring the resource group back by adding a new one with the same name.

**Delete resources**
The **Delete resources** option shows up once you've dropped a resource group from your local configuration (for example, via **Remove resource group**) while the resources it defined still exist in AWS.

When you click **Delete resources**, Lumberyard asks you to confirm deleting the AWS resources for whichever deployment is currently active in Lumberyard Editor. You must check the **It is OK that this will permanently DELETE resources** box before **Yes** becomes available.

After you click **Yes**, the deletion operation might take several minutes to complete.

**Stack resources**
The **Stack resources** table reports the condition of each AWS resource you defined for the resource group. For what this table's fields mean, see [Stack Resources Table](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md#cloud-canvas-ui-rm-stack-resources-table) in the [Working with Project Stacks ](../working-with-project-stacks.md) section.

### resource-template.json

For details about this node, see [Working with JSON Files](../working-with-json-files.md).

### lambda-function-code

The **lambda-function-code** node together with its children maps to the `lambda-function-code` directory in your project. That `lambda-function-code` directory holds the code backing the AWS Lambda function resources your resource group defines. For more information, see [The lambda-function-code Directory](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-lambda-function-code-subdirectory). See also the related notes for the [project-code ](individual-resource-group-status.md) node.

### project-code

You'll find this node at the foot of the **Administration (advanced)** section within the resource manager navigation tree. The `project-code` directory holds the code backing the AWS Lambda function resources that **Cloud Canvas Resource Manager** itself uses. For more information, see [The project-code Directory](../resource-definitions/template-extension-files.md). The **project-code** node holds file and directory child nodes. Click a file node to view or edit its contents in the detail pane. For more information, see [Editing Resource Manager Files](../editing-resource-manager-files.md).


Prerequisites: [owning command, object or section context](managing-resource-groups.md).
