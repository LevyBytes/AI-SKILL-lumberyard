# HookContext Object: HookContext Object

<a id="source-hookcontext-object"></a>

For working with Cloud Canvas Resource Manager hooks, the `HookContext` object supplies the functionality you need.

A `HookContext` object instance is obtainable from the `hooks` property of the `Context` object.

****

| Name | Description |
| --- | --- |
| call_module_handlers(module_name, handler_name, args=(), kwargs={}, deprecated=False) | Invokes the hook function named by handler_name inside the module named by module_name. Pass keyword arguments to the handler function through the kwargs parameter. The args parameter is usable only when deprecated is True. When deprecated is True, a warning about the deprecated function is surfaced. |
| call_single_module_handler(module_name, handler_name, defining_module_name, args=(), kwargs={}, deprecated=False) | Invokes a hook function defined by the gem or resource group named through the defining_module_name parameter. For what the other parameters do, see call_module_handlers. |

The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
