# The Lua Environment \(Advanced\): The Lua Environment \(Advanced\), The Lua Environment (Advanced), Adding Other VMs, Reusing Code

<a id="source-the-lua-environment-advanced"></a> <a id="source-the-lua-environment-advanced-1"></a> <a id="source-adding-other-vms"></a> <a id="source-reusing-code"></a>

Out of the box, the Lumberyard component entity Lua setup runs as a single Lua environment (a `lua_State`). That environment is bound to the `BehaviorContext` owned by the `ComponentApplication`, which gives it reach into every API operation reflected at startup.

### Adding Other VMs

You can bring in more `ScriptContext` instances by way of the `ScriptSystemBus` (either call `AddContextWithId`, or build your own and call `AddContext`). To make a new context debuggable, register it through `ScriptDebugAgentBus::RegisterContext`.

### Reusing Code

Lua lets you pull in and run scripts from other Lua files through the built-in Lua [require] function. Keep in mind that this function expects a particular path format: the path is separated by periods rather than slashes, carries no `.lua` extension, and is given relative to the Lumberyard assets directory. If, for instance, you want `require` to pull shared functionality from the project's `Scripts` directory into your scripts, code along the lines of the example below works.

```
local library = require("Scripts.MyLibraryFile")
```
