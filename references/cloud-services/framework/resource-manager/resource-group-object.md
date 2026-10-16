# ResourceGroup Object: ResourceGroup Object

<a id="source-resourcegroup-object"></a>

A resource group's configuration is wrapped up by the `ResourceGroup` object. When several resource group stacks exist for one resource group, each such stack is bound to a single deployment.

To get `ResourceGroup` object instances, use a `ResourceGroupContext` object.

****

| Name | Description |
| --- | --- |
| add_output(logical_id, description, value, force=False) | Adds an output value into the resource group's resource template. When force is False, an existing output sharing the same name is left in place; when force is True, it's overwritten. Call save_template to commit the changes. Returns True when outputs get added. |
| add_parameters(parameter_definitions, force=False) | Adds parameter definitions into the resource group's resource template. The parameter_definitions parameter is a dictionary merged into the template's parameter definitions. When force is False, existing definitions stay; when force is True, they're overwritten. Call save_template to commit the changes. Returns True when parameter definitions get added. |
| add_resources(resource_definitions, force=False, dependencies=None) | Adds resource definitions into the resource group's resource template. The `resource_definitions` parameter is a dictionary merged into the template's current `Resources` object value. When `force` is `False`, existing definitions stay; when `force` is `True`, they're overwritten. The `dependencies` parameter may be a dictionary naming a list of values appended to the existing resources' `DependsOn` list. New resources always get appended to the `AccessControl` resource's `DependsOn` list, even when the `dependencies` parameter is left off. Call `save_template` to commit the changes. Returns `True` when resource definitions get added. |
| copy_directory(, relative_destination_path='.', force=False) | Copies the contents of the named directory into the resource group's directory. When a value for relative_destination_path is given, the content lands in that subdirectory of the resource group directory. When force is False, existing files stay; when force is True, they're overwritten. Returns True when any files get copied. |
| copy_file(, relative_destination_path, force=False) | Copies a file into the resource group directory. The relative_destination_path parameter may hold just the destination file name or a destination path plus file name. When force is False, existing files stay; when force is True, they're overwritten. Returns True when the file gets copied. |
| create_file(relative_destination_path, initial_content, force=False) | Makes a file in the resource group directory. The relative_destination_path parameter may hold just the destination file name or a destination path plus file name. The initial_content parameter should hold the file's starting text content. When force is False, existing files stay; when force is True, they're overwritten. Returns True when the file gets made. |
| directory_path | The full path to the resource group directory. |
| game_cpp_code_path | The full path to where the C++ code tied to the resource group belongs. This parameter comes into play when service API client code is generated. |
| get_pending_resource_status(deployment_name) | Fetches a dictionary describing the resource group's pending resource status. To arrive at that status, the configured resource definitions, the Lambda code, and the parameter values get weighed against whatever the current definitions, code, and values are. |
| get_stack_id(deployment_name, optional=False) | Fetches the resource group's stack ID for the named deployment. When no stack exists for the resource group, throws a HandledError, or hands back None when optional holds True. |
| get_stack_parameters(deployment_name, uploader) | Fetches the stack parameter for the named deployment. The uploader parameter must be an Uploader object, used to settle the values for the ConfigurationBucket and ConfigurationKey parameters. |
| get_template_with_parameters(deployment) | Hands back a Python object holding the contents of the resource group's resource-template.json file. The template's default parameter values are set per the parameter configuration for the named deployment. |
| is_gem | True when the resource group comes from a gem; False when the resource group is defined in the project's resource-group directory. |
| name | The resource group's name. |
| remove_output(logical_id) | Takes an output value out of the resource group's resource template. Returns True when the output value was present and got removed. Call save_template to commit the changes. |
| remove_parameters(parameter_names) | Takes parameter definitions out of the resource group's resource template. The parameter_names parameter must be a list naming the parameters to remove. Returns True when the parameter definitions get removed. |
| remove_resources(resource_names) | Takes resource definitions out of the resource group's resource template. For the resource_names parameter, supply a list naming the logical names of whichever resources you want gone. Returns True when the resource definitions get removed. Call save_template to commit the changes. |
| save_template() | Writes the template property's current value out to the resource group's resource-template.json file. |
| template | A Python object holding the content of the resource group's resource-template.json file. |
| template_path | The full path to the resource group's resource-template.json file. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
