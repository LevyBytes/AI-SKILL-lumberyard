# Understanding Resource Status Descriptions: Understanding Resource Status Descriptions

<a id="source-understanding-resource-status-descriptions"></a> <a id="source-understanding-resource-status-descriptions-1"></a>

The **Cloud Canvas Resource Manager** surfaces the status of AWS resources in spots like the progress log. The list below explains the resource status codes you'll commonly see. To learn why a resource currently sits at a given status, hover your mouse over the status text in the resource manager.

**Create in progress** – AWS is currently building the resource.

**Create complete** – The resource was built successfully in AWS.

**Create failed** – AWS was unable to build the resource.

**Update in progress** – AWS is currently updating the resource.

**Update complete** – The resource was updated successfully in AWS.

**Update failed** – AWS was unable to update the resource.

**Delete in progress** – AWS is currently removing the resource.

**Delete complete** – The resource has been removed from AWS.

**Rollback in progress** – Something failed, and AWS CloudFormation is trying to return the resource to the state it was in before.

**Rollback failed** – A rollback didn't succeed. AWS resources sitting at this status inside a CloudFormation stack are left in an inconsistent state. You might need to delete the stack and recreate it.
