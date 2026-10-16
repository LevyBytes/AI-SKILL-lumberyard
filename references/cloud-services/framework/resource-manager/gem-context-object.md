# GemContext Object: GemContext Object

<a id="source-gemcontext-object"></a>

Through its properties and methods, the `GemContext` object reaches the project's gem configuration.

A `GemContext` object instance is obtainable through the `gems` property of a `Context` object.

****

| Name | Description |
| --- | --- |
| enabled_gems | A list carrying one gem object per gem enabled for the project. |
| get_by_resource_group_name(resource_group_name) | Hands back the gem object tied to the named resource group, or None when that resource group is absent or isn't tied to a gem. The resource group name matches the gem name by default, though a ResoruceGroupAlias property placed in the gem's gem.json file can override that default. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
