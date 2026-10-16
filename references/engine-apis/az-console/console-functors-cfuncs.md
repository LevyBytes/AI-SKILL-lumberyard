# AZ::Console: Console functors (cfuncs), Optional flags

<a id="source-console-functors-cfuncs"></a> <a id="source-optional-flags"></a>

Console functions let you register a command with the console that isn't tied to a specific type or value. Within Lumberyard, they exist purely as a way to let a method be invoked straight from the Lumberyard in-game console.

Two kinds of cfunc exist: `AZ_CONSOLEFUNC` for calling class member methods, and `AZ_CONSOLEFREEFUNC` for calling static ones.

For a cfunc that wraps a class member method, reach for `IConsole.h`'s `AZ_CFUNC` macro:

```
AZ_CONSOLEFUNC(_CLASS, _FUNCTION, _INSTANCE, _FLAGS, _DESC)    
```

Parameters:
+ **_CLASS**: The class holding the method (function) to be invoked.
+ **_FUNCTION**: The method serving as the callback. **Note:** Nothing in these macros ties the callback to a particular thread; making the callback handler thread-safe falls to whoever writes it.
+ **_INSTANCE**: Which class instance this method is invoked against (commonly `this`, meaning the current one).
+ **_FLAGS**: One or more `AZ::Console::FunctorFlags` for reshaping behavior. Join flags using the logical AND (`&&`) and OR (`||`) operators. When there's nothing to set, pass `FunctorFlags::None`.
+ **_DESC**: String carrying a brief, displayable blurb about the cfunc.

A couple of cfunc declarations for reference:

```
class Example
{
public:
    Example() { AZ_CONSOLEFUNC(Example, Method, this, FunctorFlags::DontReplicate, "Executes the Method method on this Example instance, invoke in the console using Example.Method"); }
    void Method(const StringSet&) {}
};
```

For a static method — or really any non-member function — declare its cfunc with the `AZ_CONSOLEFREEFUNC` macro:

```
AZ_CONSOLEFREEFUNC(_FUNCTION, _FLAGS, _DESC)   
```

Parameters:
+ **_FUNCTION**: The static method serving as the callback. **Note:** Nothing in these macros ties the callback to a particular thread; making the callback handler thread-safe falls to whoever writes it.
+ **_FLAGS**: One or more `AZ::Console::FunctorFlags` for reshaping behavior. Join flags using the logical AND (`&&`) and OR (`||`) operators. When there's nothing to set, pass `FunctorFlags::None`.
+ **_DESC**: String carrying a brief, displayable blurb about the cfunc.

Example:

```
void ForceEnableMetrics(const StringSet&) {}
    AZ_CONSOLEFREEFREEFUNC(ForceEnableMetrics, FunctorFlags::Null, "If called, force enable metrics");
```

### Optional flags

`AZ::Console` supplies a set of flags you can pass to cvar and cfunc declarations to indicate how each should be handled:

```
enum class FunctorFlags
{
    Null           = 0        // Empty flags
,   DontReplicate  = (1 << 0) // Should not be replicated (CURRENTLY UNUSED)
,   ServerOnly     = (1 << 1) // Should never replicate to clients (CURRENTLY UNUSED)
,   ReadOnly       = (1 << 2) // Should not be invoked at runtime
,   IsCheat        = (1 << 4) // Should not be shown in the console for autocomplete
,   IsDeprecated   = (1 << 5) // Command is deprecated, show a warning when invoked
,   NeedsReload    = (1 << 6) // Level should be reloaded after executing this command
,   AllowClientSet = (1 << 7) // Allow clients to modify this cvar even in release (this alters the cvar for all connected servers and clients, be VERY careful enabling this flag) (CURRENTLY UNUSED)
};
```


Prerequisites: [owning command, object or section context](overview.md).
