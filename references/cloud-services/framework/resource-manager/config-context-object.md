# ConfigContext Object: ConfigContext Object

<a id="source-configcontext-object"></a>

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
