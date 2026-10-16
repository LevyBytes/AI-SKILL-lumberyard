# Gem Object: Gem Object

<a id="source-gem-object"></a>

Access to gem-specific configuration data comes through the `Gem` object. To get `Gem` object instances, use a `GemContext` object's `enabled_gems` property.

****

| Name | Description |
| --- | --- |
| aws_directory | The full path to the gem's AWS directory. |
| aws_directory_exists | True when the gem's AWS directory is present. |
| display_name | The gem's display name. |
| file_object | A Python object holding the contents of the gem's gem.json file. |
| name | The gem's name. |
| project_resources | Project resource definitions that get merged into the project's stack template ahead of the template upload. These definitions are read out of a project-template.json file in the gem's AWS directory. |
| resource_group_name | The gem's resource group name, where one exists. A gem has a resource group name only when it carries a resource-template.json file. |
| root_directory | The full path to the gem's directory. |
| uuid | The gem's unique ID. |

The remaining properties or functions on this object belong to the resource manager's internals and shouldn't be used.
