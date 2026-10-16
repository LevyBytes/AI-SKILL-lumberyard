# HookModule Object: HookModule Object

<a id="source-hookmodule-object"></a>

The first argument handed to a hook function (and its only positional one) is a `HookModule` object representing the hook module itself. This object's properties open up access to project configuration data.

****

| Name | Description |
| --- | --- |
| context | Opens up access to a Context object. |
| hook_name | The name of the cloud gem in which the hook module is defined. |
| hook_path | The full path to the cloud gem's AWS directory where the hook module is defined. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
