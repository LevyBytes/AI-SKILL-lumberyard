# AZ::Console: Console variables (cvars)

<a id="source-console-variables-cvars"></a>

Declare a cvar with one of these two `IConsole.h` macros:

```
AZ_CVAR(_TYPE, _NAME, _INIT, _CALLBACK, _FLAGS, _DESC) //Standard cvar macro, provides no external linkage.      
```

```
AZ_CVAR_EXTERNABLE(_TYPE, _NAME, _INIT, _CALLBACK, _FLAGS, _DESC) //Cvar macro that creates a console variable with external linkage.   
```

Parameters:
+ **_TYPE**: The cvar's base type.
+ **_NAME**: The cvar's name.
+ **_INIT**: The starting value assigned to the cvar.
+ **_CALLBACK**: An optional function triggered whenever the cvar's value shifts. **Note:** Nothing in these macros pins that callback to a specific thread. Keeping the callback handler thread-safe is the implementer's job.
+ **_FLAGS**: One or more `AZ::Console::FunctorFlags` for reshaping behavior. Join flags using the logical AND (`&&`) and OR (`||`) operators. When there's nothing to set, pass `FunctorFlags::None`.
+ **_DESC**: String carrying a brief, displayable blurb about the cvar.

To bring a fresh cvar into your code, first include the `IConsole.h` header. After that, pick one of the cvar macros — `AZ_CVAR`, for instance — to declare the new console variable within your own (.cpp) files.

**Note**
Declaration of `AZ_CVAR` and `AZ_CVAR_EXTERNABLE` variables is restricted to C++ code (.cpp) files. `AZ_CVAR_EXTERNED` variables, on the other hand, may sit in C++ code (.cpp) files or header (.h) files alike.

Here are a few examples.

```
AZ_CVAR(int32_t, cl_GameServiceRefreshTimeMs, 1000, nullptr, FunctorFlags::None, "Controls the auto-refresh delay for all gameService data, time in milliseconds");
AZ_CVAR(bool,    cl_QuitOnHubDisconnect,     false, nullptr, FunctorFlags::None, "If enabled, the client executable will terminate on disconnect");
```

```
void OnConsoleResUpdate(const int32_t& a_NewWidth)
{
    // Run update for new value
}
 
AZ_CVAR(int32_t, sv_ConsoleWidth, 160, OnConsoleResUpdate, FunctorFlags::ReadOnly, "The width of the server console window");
```

```
AZ_CVAR_EXTERNABLE(uint16_t, net_ServerRateMs, 33, nullptr, FunctorFlags::ReadOnly, "Server tick rate to use for network relevent simulations");
```

If you like, use the following name prefixes to keep groups of cvars organized:
+ **sv_**: For server only cvars
+ **cl_**: For client only cvars
+ **bg_** : "Both games" for common cvars (client and server)

Prefixes like these come in handy for quickly narrowing autocomplete scope and for spotting groups of related cvars in the console. Coming up with your own prefixes works too.

To turn an existing console variable into an external (extern) one, reach for the `AZ_CVAR_EXTERNED` macro:

```
AZ_CVAR_EXTERNED(_TYPE, _NAME)    
```

Be sure the **_TYPE **and **_NAME** parameters match those of the cvar defined earlier.


Prerequisites: [owning command, object or section context](overview.md).
