# Context Object: Context Object

<a id="source-context-object"></a>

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
