# ResourceGroupContext Object: ResourceGroupContext Object

<a id="source-resourcegroupcontext-object"></a>

Access to resource group configuration data comes through the `ResourceGroupContext` object. To get a `ResourceGroupContext` object, use the `resource_groups` property of the `Context` object.

****

| Name | Description |
| --- | --- |
| get(name, optional=False) | Hands back a ResourceGroup object for the named resource group. When that resource group is absent, raises a HandledError, or none if optional is True. |
| keys() | Hands back the resource group names in a list. |
| values() | Hands back a list of ResourceGroup objects. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
