# AZ::Console: AZ::Console

<a id="source-azconsole"></a> <a id="source-azconsole-1"></a>

The `AZ::Console` class gives you a batch of macros for defining variables and mapping functions, which together let you work with in-game variables and processes. Apply the macros this class defines to set your game's console variables (cvars) and functors (cfuncs); from there, the Lumberyard console is how you get at them.

Where `AZ::Console` lives is this header: `%INSTALL-ROOT%\dev\Code\Framework\AzCore\AzCore\Console\IConsole.h`

**Note**
The console living inside `AzCore` is a console-and-cvar system built to supplant the legacy CryEngine console and cvar system. It carries no CryEngine code and depends on nothing but `AzCore`.

`AZ::Console` features:
+ ***Stubbed*** support for multiplayer (as of v1.24). Eventually Lumberyard plans to enable cvar replication across multiplayer instances by way of GridMate.
+ Basic access protections plus anti-cheat mechanisms for locking cvars and cfuncs down in release builds.
+ Default coverage for a number of C++ types, among them bool (Boolean), stdint (all types), floats, doubles, vectors and quaternions, and enums (enumerations).
+ Type support that's flexible and expandable. Adding new cvar types is possible without any direct changes to the console code.
+ Backward coverage for the legacy CryEngine console, chiefly so users aren't thrown off. From the in-game console, legacy cvars and `AZ_CVAR` cvars are indistinguishable.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-console.md)

**Important**
As of Amazon Lumberyard version 1.24, AZ::Console does not support the following features present in the CryEngine console:
Naming a cvar to register it at runtime. The old workflow let you register a CryEngine cvar via `IConsole->Register<String/Int/Float>()` and afterward read its value back through `IConsole->GetCVar()`. Under `AZ::Console`, by contrast, a cvar has to be declared at build time with one of IConsole.h's macros.
Custom cvar and cfunc autocomplete callbacks. Previously you could author an autocomplete callback and hang it off a CryEngine cvar. For now `AZ::Console` has no such capability.
Reaching the console remotely. The CryEngine console opened the door to remote access by binding a socket to a chosen port and watching there for console commands arriving on it. For now `AZ::Console` has no such capability.

**Topics**
+ [Console variables (cvars)](console-variables-cvars.md)
+ [Console functors (cfuncs)](console-functors-cfuncs.md)
+ [Optional flags](console-functors-cfuncs.md)
+ [Adding support for new console variable types](adding-support-for-new-console-variable-types.md)
