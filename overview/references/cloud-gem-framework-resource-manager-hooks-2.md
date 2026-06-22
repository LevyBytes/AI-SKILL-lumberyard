# Cloud Gem Framework Resource Manager Hooks (part 2)

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### ResourceGroup Object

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

### ResourceGroupContext Object

Access to resource group configuration data comes through the `ResourceGroupContext` object. To get a `ResourceGroupContext` object, use the `resource_groups` property of the `Context` object.

****

| Name | Description |
| --- | --- |
| get(name, optional=False) | Hands back a ResourceGroup object for the named resource group. When that resource group is absent, raises a HandledError, or none if optional is True. |
| keys() | Hands back the resource group names in a list. |
| values() | Hands back a list of ResourceGroup objects. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### StackContext Object

The `StackContext` object offers a set of helper functions handy for working with AWS CloudFormation stacks. To get a `StackContext` object instance, use the `stack` property of the `Context` object.

****

| Name | Description |
| --- | --- |
| confirm_stack_operation(stack_id, stack_description, args, pending_resource_status, ignore_resource_types = []) | Shows the pending changes alongside a confirmation prompt for the pending stack operation. The `args` parameter should hold the command's parsed command line arguments; it lets the function skip prompts when the needed `--confirm-...` options were supplied. The `ignore_resource_types` parameter lists resource types kept out of the change list shown to the user. This parameter screens out changes to the `Custom::EmptyDeployment` resource. |
| create_using_template(stack_name, template_body, region, created_callback=None, capabilities=[]) | Kicks off a stack creation operation from the template you supply. Streams stack events until the create finishes. When created_callback isn't None, its value must be a callable taking the created stack ID as its sole parameter. |
| create_using_url(stack_name, template_url, region, parameters=None, created_callback=None, capabilities=[]) | Kicks off a stack creation operation from a template named by a URL. Streams stack events until the create finishes. When created_callback isn't None, its value must be a callable taking the created stack ID as its sole parameter. |
| delete(stack_id, pending_resource_status=None) | Kicks off a stack delete operation and streams stack events until the delete finishes. When supplied, the `pending_resource_status` parameter names the resources to clear out of an Amazon S3 bucket as a prelude to deleting the bucket itself. To get a value for this parameter, call the `get_pending_resource_status` function on a `ResourceGroup` object or on the `StackContext` object. Prepping an S3 bucket for deletion clears every object out of the bucket, unless the bucket declares a `DeletionPolicy` property value of `Retain`. |
| describe_resources(stack_id, recursive=True, optional=False) | Calls the AWS CloudFormation `describe_stack_resources` API to return a description of a stack's resources. The `StackResources` structure's content is turned into a dictionary keyed on each resource's logical ID. When `recursive` is `True`, descriptions of resources in the nested stacks come back too. In that case a resource's logical ID takes the form *<nested-stack-logical-id>*.*<nested-resource-logical-id>*. When the stack is missing, a `HandledError` is raised if `optional` is `False`. Otherwise an empty dictionary comes back. |
| describe_stack(stack_id, optional=False) | Hands back a dictionary holding the data a call to the AWS CloudFormation describe_stacks API returns. When the stack is missing, throws a HandledError, or hands back None when optional holds True. |
| get_current_parameters(stack_id) | Fetches a stack's current AWS CloudFormation template parameter values. |
| get_current_template(stack_id) | Fetches a Python object holding the stack's current AWS CloudFormation template. |
| get_pending_resource_status(stack_id, new_template={}, new_parameter_values={}, new_content_paths={}) | Fetches a dictionary describing a stack's pending resource status. To arrive at that status, the configured resource definitions, the Lambda code, and the parameter values get weighed against whatever the current definitions, code, and values are. The `new_template` parameter is the resource definition template the stack's current template gets compared against. The `new_parameter_values` parameter is a dictionary of parameter values compared against the stack's current parameter values. The `new_content_paths` parameter is a dictionary mapping logical resource names onto a list of full directory or file paths. Where each resource's content sits is what those paths point to. Should any of those files have shifted since the prior resource status update, that resource is flagged with pending update status. |
| get_physical_resource_id(stack_id, logical_resource_id, expected_type=None, optional=False) | Fetches the physical ID of a resource in the named stack. When expected_type is given, the resource type is checked against it. Should the returned type differ from the one named, raises a HandledError. When the named resource is missing, throws a HandledError, or hands back None when optional holds True. |
| get_resource_arn(stack_id, logical_resource_id) | Fetches the ARN for a resource in the named stack. |
| get_stack_status(stack_id) | Retrieves the stack's status information. Under the hood it invokes the AWS CloudFormation describe_stacks API, then returns the StackStatus property off the first entry in the response's Stacks array. |
| id_exists(stack_id) | Reports whether a stack with the given ID (ARN) exists. |
| name_exists(stack_name, region) | Reports whether a stack with the given name exists in the given region. |
| update(stack_id, template_url, parameters={}, pending_resource_status={}, capabilities={}) | Kicks off a stack update operation and streams stack events until the update finishes. When supplied, the `pending_resource_status` parameter names the resources to clear out of an S3 bucket as a prelude to deleting the bucket itself. To get a value for this parameter, call the `get_pending_resource_status` function on a `ResourceGroup` object, or on the `StackContext` object. Prepping an S3 bucket for deletion clears every object out of the bucket, unless the bucket declares a `DeletionPolicy` property value of `Retain`. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### ViewContext Object

Methods that emit Cloud Canvas Resource Manager output messages live on the `ViewContext` object. Hook functions seldom need these functions. For more, consult this object's source code.

### Uploader Object

An `Uploader` object function lets you push content into the project global area of the project's `Configuration` bucket. `Uploader` object instances are handed to the hook functions `before_project_update`, `after_project_update`, `before_resource_group_update`, and `after_resoruce_group_update`.

****

| Name | Description |
| --- | --- |
| context | The current Context object. |
| bucket | The name of the project's Configuration bucket. |
| key | The object name prefix applied when uploaded objects get named. |
| upload_content(name, content, description) | Pushes up the supplied content, naming the object key + '/' + name. The user sees a description of what was uploaded. |
| upload_file(name,path) | Pushes up a file using key + '/' + name as the object name. |
| upload_dir(name, path, alternate_root = None) | Uses key + '/' + name as the base object name to recursively push up a directory's contents. When alternate_root isn't None, the value given is used as the object name prefix in place of key. |
| zip_and_upload_directory(directory_path, file_name=None, aggregated_directories=None, aggregated_content=None) | Recursively packs a directory's contents into a `.zip` file. It uploads that file using *key* + '/' + *directory-name*.zip as the object name. The `directory-name` is the name of the directory at the tail of `directory_path`. The `file_name` argument lets you swap out the *directory-name*.zip part of the object name. The `aggregated_directories` argument may be an optional dictionary naming the paths of extra directories whose contents go into the `.zip` file. Its keys are the path location inside the `.zip` file where the content lands. The `aggregated_content` argument may be a dictionary holding extra content to put into the `.zip` file. Its keys are the path location inside the `.zip` file where the content lands. |

### Update Hook Functions

A cloud gem's `Gem\<gem-name>\AWS\resource-manager-code\update.py` file is where update hooks get implemented. When the module defines update hooks, resource manager invokes the functions below using the parameters laid out in the [Hook Function Parameters](#cloud-canvas-cloud-gem-framework-ccrm-hooks-function-parameters) section.

### after_project_updated

Once a project stack update operation wraps up successfully, the `after_project_updated` hook function runs.

****

| Parameter | Description |
| --- | --- |
| project_uploader | An Uploader object available for pushing up extra data. |

### after_resource_group_updated

Once a resource group stack update operation wraps up successfully, the `after_resource_group_updated` hook function runs.

****

| Parameter | Description |
| --- | --- |
| deployment_name | The name of the deployment that got updated. |
| resource_group_name | The name of the resource group that got updated. |
| resource_group_uploader | An Uploader object available for pushing up extra data. |

### before_project_updated

Just before a project stack update operation starts, the `before_project_updated` hook function runs.

****

| Parameter | Description |
| --- | --- |
| project_uploader | An Uploader object available for pushing up data for the operation. |

### before_resource_group_updated

Just before a resource group stack update operation starts, the `before_resource_group_updated` hook function runs.

****

| Parameter | Description |
| --- | --- |
| deployment_name | The name of the deployment being updated. |
| resource_group_name | The name of the resource group being updated. |
| resource_group_uploader | An Uploader object usable for pushing up extra data. |

### gather_writable_check_list

Ahead of an update operation, the `gather_writable_check_list` hook function runs to assemble a list of writable files. Should any of the local files due for update be read-only, resource manager offers the user a chance to make them writable (for example, through a source control system).

****

| Parameter | Description |
| --- | --- |
| check_list | A list of the full paths of writeable files. |

### Command Hook Functions

When the following command line hook functions are present in a module, they live in a cloud gem's `Gem\<gem-name>\AWS\resource-manager-code\command.py` file. Resource manager invokes the functions below using the parameters in the [Hook Function Parameters](#cloud-canvas-cloud-gem-framework-ccrm-hooks-function-parameters) section.

### add_cli_commands

Extends the command line parser with extra commands. Invoked ahead of command line argument parsing. For command line parsing, Cloud Canvas Resource Manager relies on the Python  module. Commands are sorted into a set of different subparsers. As an example, the commands `lmbr_aws project list-resources` and `lmbr_aws deployment list` use the subparsers `project` and `deployment`, which respectively declare a `list-resources` and a `list` command.

****

| Parameter | Description |
| --- | --- |
| subparsers | The subparser collection object that the argparse add_subparsers function returns. Use the hook function to attach a subparser to the collection, then attach the commands to that subparser. |
| add_common_args | Attaches a set of shared arguments to a command. The arguments this function adds are below. For what these arguments do, see [Using the Cloud Canvas Command Line](cloud-canvas-command-line.md). `--aws-access-key` `--aws-secret-key` `--profile` `--assume-role` `--root-directory` `--game-directory` `--aws-directory` `--user-directory` `--verbose` `--no-prompt` These shared arguments are handled by `lmbr_aws`. The hook seldom processes these options. This function can take these parameters: `parser` – the `argparse` parser object the arguments get attached to. `no_assume_role` – `True` says the `--assume-role` shared argument isn't added; `False` says it is. |

### add_cli_view_commands

Attaches extra methods onto the `ViewContext` object. Invoked ahead of other command line commands.

****

| Parameter | Description |
| --- | --- |
| view_context | A ViewContext object. |

### add_gui_commands

Attaches commands to the Cloud Canvas Resource Manager within Lumberyard Editor. The first time the resource manager window opens, Lumberyard Editor sets up the resource manager Python subsystem, which then calls `add_gui_commands`.

****

| Parameter | Description |
| --- | --- |
| handlers | A dictionary mapping user interface command names to the handler functions that act on them. The command names reach Python from the user interface. |

### add_gui_view_commands

Attaches extra methods onto the `ViewContext` object. Invoked ahead of a GUI command running.

****

| Parameter | Description |
| --- | --- |
| view_context | A ViewContext object. |
