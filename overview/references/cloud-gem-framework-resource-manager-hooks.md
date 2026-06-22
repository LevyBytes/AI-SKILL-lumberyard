# Cloud Gem Framework Resource Manager Hooks (part 1)

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

### Cloud Gem Framework Resource Manager Hooks

The Cloud Canvas Resource Manager keeps the AWS resources your game relies on in sync with how those resources are defined in the game's source code. There are times, though, when you'll want to layer extra behavior onto these processes. With the Dynamic Content Cloud Gem, for example, any default packages for the project have to be uploaded right after you create a new deployment.

For cloud gems, the resource manager supplies several Python hook modules. You'll find the code for them in the `resource-manager-code` directory inside the cloud gem's AWS directory (for instance, `\dev\Gems\CloudGemDynamicContent\AWS\resource-manager-code`).

These are the supported modules:
+ `update.py` – Holds functions that run both before and after stack update operations. See [Update Hook Functions](#cloud-canvas-cloud-gem-framework-ccrm-hooks-update-hook-functions) for more.
+ `command.py` – Holds functions that extend the resource manager with new CLI and GUI support. See [Command Hook Functions](#cloud-canvas-cloud-gem-framework-ccrm-hooks-command-hook-functions) for more.

### Hook Function Parameters

Every hook function receives the following when called:
+ One parameter standing in for the hook function
+ A few keyword arguments unique to each hook function

That first parameter standing in for the hook function is a [`HookModule` object](#cloud-canvas-cloud-gem-framework-ccrm-hooks-hookmodule-object). The key property the `HookModule` object exposes is `context`, a [Context Object](#cloud-canvas-cloud-gem-framework-ccrm-hooks-context-object). Through the `Context` object, your hook function reaches the project's Cloud Canvas Resource Manager configuration data.

### Futureproofing Your Functions

Whenever you author a hook function, make Python's `**kwargs` construct its final argument. With that in place, your function can quietly take in (and disregard) any arguments that later versions of resource manager might tack on after you wrote it.

Imagine, for instance, that resource manager hands your hook function `arg_a` and `arg_b` arguments. You'd declare the hook function this way:

```
def a_hook(hook, arg_a, arg_b, **kwargs)
```

Down the road, when resource manager introduces an `arg_c` argument, your hook function keeps working. It still takes `arg_a` and `arg_b`, yet can disregard `arg_c` since `arg_c` came in through the `kwargs` parameter.

### Cloud Canvas Resource Manager Objects

Cloud Canvas Resource Manager ships with Python objects that let you reach project configuration data and run a variety of project operations.

**Note**
You'll find the source for these objects in the Lumberyard `dev\Tools\lmbr_aws\AWSResourceManager` directory.

### Context Object

Properties on the `Context` object reach project configuration and run operations such as adding resource definitions into a resource group template.

A `Context` object instance is obtainable from the `context` property of the `HookModule` object instance handed to hook functions.

****

| Name | Description |
| --- | --- |
| aws | An AWSContext object. |
| config | A ConfigContext object. |
| gem | A GemContext object. |
| hooks | A HookContext object. |
| resource_groups | A ResourceGroupContext object. |
| stack | A StackContext object. |
| view | A ViewContext object. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### AWSContext Object

Helper functions and properties tied to AWS clients and credentials live on the `AWSContext` object.

You obtain an `AWSContext` object instance from the `aws` property on a `Context` object.

****

| `Name` | Description |
| --- | --- |
| assume_role(logical_role_id, deployment_name) | Takes on a role using the current AWS credentials. Any new clients made through the `client` function then run on the temporary credentials that assuming the role produced. Those credentials last 3600 seconds (5 minutes). The `logical_role_id` parameter may be the logical name of an `AWS::IAM::Role` resource declared in the `project-template.json` or `deployment-access-template.json` files. For a role declared in the `deployment-access-template.json` file, the `deployment_name` pins down which actual role gets assumed. |
| client(service_name, region=None, use_role=True) | Builds a Python AWS API (boto3) client for the AWS service you name. When `use_role` is `True`, the client runs on the credentials produced by the earlier `assume_role` call. What comes back wraps the real boto3 client object. That wrapper records every API call attempt and response when `lmbr_aws` is passed the `--verbose` option, which helps with debugging. The wrapper also retries with exponential back off. |
| get_credentials_file_path() | Hands back the full path to the .aws/credentials file. |
| get_default_profile() | Fetches the name of the AWS credentials profile applied by default whenever clients are made. |
| get_temporary_credentials(logical_role_id, deployment_name, duration_seconds) | Produces temporary credentials by assuming a role with the current credentials. The `logical_role_id` parameter may be the logical name of an `AWS::IAM::Role` resource declared in the `project-template.json` or `deployment-access-template.json` files. For a role declared in the `deployment-access-template.json` file, the `deployment_name` identifies which actual role gets assumed. What's returned is a Python `dict` carrying these properties: `AccessKeyId` `SecretAccessKey` `SessionToken` |
| load_credentials() | Hands back an AWSCredentials object holding the data read out of the .aws/credentials file. |
| profile_exists(profile_name) | Reports whether the named profile is present in the .aws/credentials file. |
| save_credentials(credentials) | Writes a modified AWSCredentials object back into the .aws/credentials file. |
| session | The boto3 session object that client() relies on. |
| set_default_profile | Picks the AWS credentials profile to apply when clients are made. Doing so resets the session property. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### AWSCredentials Object

AWS credential data read from the `.aws/credentials` file is held by the `AWSCredentials` object. At heart it wraps a Python `ConfigParser` object. The `AWSCredentials` object copes with the AWS credential file's reliance on the `default` section, which clashes with the way `ConfigParser` treats defaults.

To get hold of an `AWSCredentials` object instance, call the `load_credentials` function on an `AWSContext` object.

****

| Name | Description |
| --- | --- |
| add_section(section_name) | Adds a section. |
| get(section_name, option_name) | Reads the value of an option within a section. |
| has_option(section_name, option_name) | Reports whether an option is present in a section. |
| has_section(section_name) | Reports whether a section is present. |
| items(section_name) | Hands back a list of the name-value pairs for a section's options. |
| options(section_name) | Hands back a list of the options in a section. |
| read(path) | Loads credentials out of the file at the path you give. |
| remove_option(section_name, option_name) | Takes an option out of a section. |
| remove_section(section_name) | Takes a section out. |
| sections() | Hands back a list of section names. Each profile shows up as one section. |
| set(section_name, option_name, value) | Assigns a value to an option. |
| write(path) | Writes credentials out to the file at the path you give. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### ConfigContext Object

The `ConfigContext` object carries properties and functions for reaching project and deployment configuration data.

A `ConfigContext` object instance is obtainable from the `config` property of a `Context` object.

****

| Name | Description |
| --- | --- |
| aws_directory_path | The full path to whichever game project is currently enabled (decided by the bootstrap.cfg file or by options handed to lmbr_aws). |
| base_resource_group_directory_path | Where the resource groups the project itself defines (rather than those defined by gems) reside. Typically this is the resource-group subdirectory under the directory named by aws_directory_path. |
| clear_user_default_deployment() | Wipes out the default deployment setting. |
| clear_user_default_profile() | Wipes out the default AWS credentials profile name. The .aws/credentials file isn't touched by this. The default profile's name is held in the Cloud Canvas Resource Manager user settings file. |
| configuration_bucket_name | The name of the project's Configuration Amazon S3 bucket. |
| `copy_default_lambda_function_content` `(destination_path)` | Copies the default Lambda function content over to the location you specify. |
| copy_default_project_content(destination_path) | Copies the contents of the default project AWS directory over to the location you specify. |
| copy_default_resource_group_content(destination_path) | Copies the default resource group's content over to the location you specify. |
| copy_example_resource_group_content(destination_path) | Copies the example resource group's content over to the location you specify. |
| default_deployment | The deployment that serves as the current user's default, if a default name was set. When one has been set, this equals user_default_deployment; otherwise it equals project_default_deployment. |
| deployment_access_template | A Python object holding the content of the deployment access template file. |
| deployment_access_template_path | The full path to the project's deployment-access-template.json file. |
| deployment_names | A list holding the names of the project's deployments. |
| deployment_stack_exists(deployment_name) | Reports whether a given deployment stack exists. |
| finalize_deployment_stack_ids(deployment_name) | Locks in the pending deployment and deployment access stack IDs as the deployment's real stack IDs. See set_pending_deployment_stack_id and set_pending_deployment_access_stack_id. |
| game_directory_path | The full path to whichever game project is currently enabled (decided by the bootstrap.cfg file or the options handed to lmbr_aws). |
| gem_directory_path | The full path to where gems are defined. This is the Gems subdirectory under the directory named by root_directory_path. |
| get_default_deployment_stack_name(deployment_name) | Fetches the default stack name for the deployment with the given name. |
| get_deployment_access_stack_id(deployment_name, optional=False) | Fetches the ARN of a deployment access stack. When the named deployment stack is missing, throws a HandledError, or hands back None when optional holds True. |
| get_deployment_stack_id(deployment_name, optional=False) | Fetches the ARN of a deployment stack. When the named deployment stack is missing, throws a HandledError, or hands back None when optional holds True. |
| get_game_directory_name() | Reads the game directory's name out of the bootstrap.cfg file. |
| get_project_stack_name() | Reads the project stack's name. |
| get_protected_depolyment_names() | Hands back a list of the protected deployment names. See protect_deployment and unprotected_deployment for more. |
| get_resource_group_stack_id(deployment_name, resource_group_name, optional=False) | Fetches the ARN of a resource group stack. When the named resource group stack is missing, throws a HandledError, or hands back None when optional holds True. |
| local_project_settings_path | Full path to the file holding project settings that live in a source-controlled file (rather than settings stored in AWS). Usually this is the local-project-settings.json file in the directory named by aws_directory_path. |
| no_prompt | When True, indicates the --no-prompt option was handed to lmbr_aws. Scripts calling lmbr_aws typically use this option. When it's set, the hook function should raise an error rather than prompt the user. |
| project_code_path | The path to the project's project-code directory. |
| project_default_deployment | The deployment marked as the project's default, if any. See also user_default_deployment and default_deployment. |
| project_initialized | True when the project has been initialized and project_stack_id holds a value; otherwise False. |
| project_resource_handler_id | The ARN of the ProjectResourceHandler Lambda function. Cloud Canvas–defined resource templates require this value as the ProjectResourceHandler parameter value. |
| project_settings | A ProjectSettings object holding project settings loaded out of AWS (rather than the content of local_project_settings). |
| project_stack_id | The project stack ID, once the project stack has been created. |
| project_template | A Python object holding the content of the project template file. |
| project_template_path | The full path to the project's project-template.json file. |
| protect_deployment(deployment_name) | Flags a deployment as protected. Special confirmation is then needed before you can attach debug builds of the game to protected deployments. See also unprotect_deployment and get_protected_deployment_names. |
| refresh_user_settings() | A function that reloads the user_settings object out of the user settings file. |
| release_deployment | The deployment that has been designated as the project's release deployment. |
| remove_deployment(deployment_name) | Drops a deployment from the project's configuration. |
| root_directory_path | The full path to the Lumberyard root directory (the \dev directory), which holds the project-specific directories. |
| save_deployment_access_template() | Writes the current deployment_access_template object out to the project's deployment-access-template.json file. |
| save_deployment_template() | Writes the current deployment_template object out to the project's deployment-template.json file. |
| save_project_template() | A function that writes the current project_template object out to the project's project-template.json file. |
| set_pending_deployment_access_stack_id(deployment_name, deployment_access_stack_id) | Records the ID for a deployment access stack currently being created. See finalize_deployment_stack_ids and set_pending_deployment_stack_id for more. |
| set_pending_deployment_stack_id(deployment_name, deployment_stack_id) | Records the ID for a deployment stack currently being created. See finalize_deployment_stack_ids and set_pending_deployment_access_stack_id for more. |
| set_project_default_deployment(deployment_name) | Picks the default deployment for the project. Overridden by the user's default deployment value when one is set. |
| set_release_deployment(deployment_name) | Picks the release deployment for the project. |
| set_user_default_deployment(deployment_name) | Picks the default deployment for the user. Once set, it overrides the project default deployment. |
| set_user_default_profile(profile_name) | Picks the user's default AWS credentials profile. The user's .aws/credentials file isn't touched; the default profile's name is held in the Cloud Canvas Resource Manager user settings file. |
| unprotect_deployment(deployment_name) | Undoes what protect_deployment did. |
| user_default_deployment | The deployment the current user has marked as their default. See project_default_deployment and default_deployment for more. |
| user_default_profile | The user's default AWS profile name as read out of user settings. |
| user_directory_path | The full path to the user directory inside the Lumberyard cache directory. User-specific configuration lives here. |
| user_settings | A Python object holding the contents of the user settings file. |
| user_settings_path | The full path to the JSON-format text file resource manager uses for storing user-specific configuration. That configuration covers default deployment and AWS credentials profile names. This path is usually the user-settings.json file in the directory named by user_directory_path. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### Gem Object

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

### GemContext Object

Through its properties and methods, the `GemContext` object reaches the project's gem configuration.

A `GemContext` object instance is obtainable through the `gems` property of a `Context` object.

****

| Name | Description |
| --- | --- |
| enabled_gems | A list carrying one gem object per gem enabled for the project. |
| get_by_resource_group_name(resource_group_name) | Hands back the gem object tied to the named resource group, or None when that resource group is absent or isn't tied to a gem. The resource group name matches the gem name by default, though a ResoruceGroupAlias property placed in the gem's gem.json file can override that default. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### HandledError Object

A `HandledError` object is a Python `Exception` object. Inside a hook function you can use it to surface an expected error without generating a stack trace. As a rule, resource manager treats other exception kinds as unexpected errors and may surface extra debug detail that users aren't meant to see for expected errors.

The `AWSResourceManager.errors` module (`\dev\Tools\lmbr_aws\AWSResourceManager\errors.py`) is where the **HandledError** class is defined. The example below shows how to make an instance.

```
from AWSResourceManager.errors import HandledError

def my_function():
    if something_is_wrong:
        raise HandledError('Something is wrong.')
```

### HookModule Object

The first argument handed to a hook function (and its only positional one) is a `HookModule` object representing the hook module itself. This object's properties open up access to project configuration data.

****

| Name | Description |
| --- | --- |
| context | Opens up access to a Context object. |
| hook_name | The name of the cloud gem in which the hook module is defined. |
| hook_path | The full path to the cloud gem's AWS directory where the hook module is defined. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### HookContext Object

For working with Cloud Canvas Resource Manager hooks, the `HookContext` object supplies the functionality you need.

A `HookContext` object instance is obtainable from the `hooks` property of the `Context` object.

****

| Name | Description |
| --- | --- |
| call_module_handlers(module_name, handler_name, args=(), kwargs={}, deprecated=False) | Invokes the hook function named by handler_name inside the module named by module_name. Pass keyword arguments to the handler function through the kwargs parameter. The args parameter is usable only when deprecated is True. When deprecated is True, a warning about the deprecated function is surfaced. |
| call_single_module_handler(module_name, handler_name, defining_module_name, args=(), kwargs={}, deprecated=False) | Invokes a hook function defined by the gem or resource group named through the defining_module_name parameter. For what the other parameters do, see call_module_handlers. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.

### ProjectSettings Object

The project configuration data kept in the `project-settings.json` file inside the project's Amazon S3 `Configuration` bucket is managed by the `ProjectSettings` object.

****

| Name | Description |
| --- | --- |
| get_deployment(deployment_name) | Hands back the configuration dictionary for the named deployment. That dictionary holds these keys: `DeploymentStackId` – the ARN of the deployment stack. `DeploymentAccessStackId` – the ARN of the deployment access stack. `resource-group` – the deployment's resource group configuration dictionary. For what this value holds, see `get_resource_group_settings`. |
| get_deployments() | Hands back the whole configuration dictionary for deployments, keyed on deployment name. The special deployment name *, holding settings shared by all deployments, may be present. For what the value dictionary holds, see get_deployment. |
| get_project_default_deployment() | Hands back the project's default deployment. |
| get_release_deployment() | Hands back the project's release deployment. |
| get_resource_group_settings(deployment_name) | Hands back a dictionary holding the resource group configuration for the named deployment, keyed on resource group name. The special resource group name `*`, holding settings shared by all resource groups, may be present. Each value is a dictionary carrying this key: `parameter` – a dictionary holding parameter values for the resource group template. |
| remove_deployment(deployment_name) | Drops the configuration for the named deployment. Call save to commit the change. |
| remove_project_default_deployment() | Wipes out the project's default deployment. Call save to commit the change. |
| remove_release_deployment() | Wipes out the project's release deployment. Call save to commit the change. |
| save() | Writes the current configuration out to the Amazon S3 bucket. |
| set_project_default_deployment(deployment_name) | Picks the project's default deployment. Call save to commit the change. |
| set_release_deployment(deployment_name) | Picks the project's release deployment. Call save to commit the change. |
