# Template Driver Debugging, Az Console, Creating An Az Module That Is Not A Gem, Using The Twitch Chat Gem ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Template Driver Debugging; AZ::Console; Creating an AZ Module That Is Not a Gem; Using the Twitch Chat Gem; Setting Sequence Properties; Color Correction Node; Adding a Depth of Field Node; Environment Node.

## Template Driver Debugging

### Template Driver Debugging

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

Template drivers run from the AZ Code Generator executable by way of Python, so debugging them outright isn't possible. You can still step through your driver and template code (Jinja2 included) using the `debug.py` file that ships with AZ Code Generator.

**To debug a template driver with a Python debugger like PyCharm or Visual Studio**

1. Have the debugger run the `Bin64\azcg\debug.py` file. That file kicks off the utility to produce the input JSON and then emulates a code-generation pass in Python, so you can debug as though attached to the utility.

1. Point the working directory at `Bin64\azcg`.

1. Put the arguments for `AzCodeGenerator.exe` into a file, one argument per line. Or reuse a Waf-generated arguments file as covered in [Waf Debugging with AZ Code Generator](az-code-gen-waf-debugging.md).

1. Hand that arguments file, with `@` in front of it, to the script as its argument.

These arguments have to be supplied:
   +  `-codegen-script` – Absolute path to the driver script you want to debug.
   +  `-input-path` – Absolute path that source file paths resolve against. Typically it matches the wscript location for a given target.
   +  `-input-file` – Relative path from the input path to the source file used as input.
   +  `-output-file` – Absolute path where the generated code gets written.

Once you've finished the preceding steps, you'll be ready to launch your debugger and set breakpoints in your driver script.

For the full rundown of AZ Code Generator parameters, see [AZ Code Generator Parameters](az-code-gen-parameters.md).

## AZ::Console

### AZ::Console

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

![[Image NOT FOUND]]

**Important**
As of Amazon Lumberyard version 1.24, AZ::Console does not support the following features present in the CryEngine console:
Naming a cvar to register it at runtime. The old workflow let you register a CryEngine cvar via `IConsole->Register<String/Int/Float>()` and afterward read its value back through `IConsole->GetCVar()`. Under `AZ::Console`, by contrast, a cvar has to be declared at build time with one of IConsole.h's macros.
Custom cvar and cfunc autocomplete callbacks. Previously you could author an autocomplete callback and hang it off a CryEngine cvar. For now `AZ::Console` has no such capability.
Reaching the console remotely. The CryEngine console opened the door to remote access by binding a socket to a chosen port and watching there for console commands arriving on it. For now `AZ::Console` has no such capability.

**Topics**
+ [Console variables (cvars)](#az-console-cvars)
+ [Console functors (cfuncs)](#az-console-cfuncs)
+ [Optional flags](#az-console-flags)
+ [Adding support for new console variable types](#az-console-new-types)

### Console variables (cvars)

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

### Console functors (cfuncs)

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

### Adding support for new console variable types

Bringing in a new cvar type comes down to overriding a pair of template methods: one turns your custom type into a space-delimited string, the other rebuilds it from a vector of such space-delimited string inputs.

By way of example, an override round-tripping `AZ::Vector3` between a string and a value is declared like this:

```
namespace AZ
{
    // CVar compatibility
    namespace ConsoleTypeHelpers
    {
        template <>
        AZStd::string ValueToString<AZ::Vector3>(const AZ::Vector3& a_Value);

template <>
        bool StringSetToValue<AZ::Vector3>(AZ::Vector3& a_OutValue, const StringSet& a_Arguments);
    }
}
```

## Creating an AZ Module That Is Not a Gem

### Creating an AZ Module That Is Not a Gem

****

| --- |
| AZ modules are in preview release and subject to change.  |

From Lumberyard 1.5 onward, every gem is itself an AZ module, which makes spinning up a fresh gem the recommended way to get an AZ module. Still, when your project needs an AZ module that specifically cannot be a gem, work through the steps given here.

### A. Start with a Gem

Gems already hold every bit of code an AZ module needs, so the path of least resistance is to spin up a gem and afterward strip the gem-ness back out. A side benefit: your brand-new gem hands the code sensible, intuitive names automatically. For a rundown of what a fresh gem gives you, see [Parts of an AZ Module, Explained](az-module-parts.md).

**To create and modify a gem**

1. Get going by building a gem through these steps:

1. Launch the Lumberyard Project Configurator, which you'll find at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. With Visual Studio 2017 as the build platform, for instance, that puts the Project Configurator at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. Pick your project (the default being **SamplesProject**).

1. Click **Enable Gems**.

1. Click **Create a New Gem**.

1. Supply a name for the module you're creating. (Throughout this page the example sticks with "HelloWorld".)

1. Click **Ok**.

1. Relocate and rename the `code` directory out of the new gem to wherever you'd like it. For instance, move the directory

`dev/Gems/HelloWorld/Code`

to

`dev/Code/<optional subfolder>/HelloWorld`

1. To strip away the gem's remaining noncode pieces, delete the directory `dev/Gems/HelloWorld`.

### B. Modify the AZ Module Declaration

Because an AZ module that isn't a gem must not carry a UUID in its name, you have to adjust the gem's `.cpp` file to suit.

**To modify the `.cpp` file**

1. Strip out the code resembling what's shown here:

```
   // DO NOT MODIFY THIS LINE UNLESS YOU RENAME THE GEM
   // The first parameter should be GemName_GemIdLower
   // The second should be the fully qualified name of the class above
   AZ_DECLARE_MODULE_CLASS(HelloWorld_010c14ae7f0f4eb1939405d439a9481a, HelloWorld::HelloWorldModule)
   ```

1. Swap the `AZ_DECLARE_MODULE_CLASS` declaration for one following this syntax:

```
   AZ_DECLARE_MODULE_CLASS(HelloWorld, HelloWorld::HelloWorldModule)
   ```

That first argument (`HelloWorld`) is a unique identifier destined for your `project.json` file, and it ought to match your wscript's `target` field — both of which you'll get to in a later step. As for the second argument, it's simply the fully qualified class name your `.cpp` file already declares.

### C. Remove CryEngine References (Optional)

If your module doesn't touch any CryEngine code (for instance, it never reaches for `gEnv`), carry out these extra steps.

**To remove CryEngine references**

1. Apply the edits below to your `.cpp` file (here, that's `HelloWorldModule.cpp`).

1. Remove `#include <platform_impl.h>`

1. Remove `#include <IGem.h>`

1. Add `#include <AzCore/Module/Module.h>`

1. Change `HelloWorldModule` to inherit directly from `AZ::Module` instead of from `CryHooksModule`.

1. Remove the following include statement from the `StdAfx.h` file:

`#include <platform.h> // Many CryCommon files require that this be included first.`

### D. Modify the Wscript and Waf Spec Files

Your next job is to edit the default wscript file to drop the gem-specific commands, register your module's directory in the wscript, and list your module in the right [waf spec files](waf-files-spec-file.md).

**To modify the wscript and waf spec files**

1.  Reshape the wscript's contents so they look like this:

```
   def build(bld):
       bld.CryEngineModule(
           target          = 'HelloWorld',
           vs_filter       = 'Game', # visual studio filter path
           file_list       = 'HelloWorld.waf_files',
           platforms       = ['all'],
           configurations  = ['all'],
           pch             = ['source/StdAfx.h'],
           use             = ['AzFramework'],
           includes        = ['include', 'source'],
       )
   ```

1. Modify the wscript in a parent directory so that waf recurses your module's directory, as in the following example.

```
   # ...

SUBFOLDERS = [
       # ...,
       'HelloWorld'
       ]

# ...
   ```

1. To enable waf to build your module, add the module to the appropriate waf spec files in your Lumberyard directory (`dev\_WAF_\specs\*.json`), as in the following example:

```
   {
       // ...
       "modules":
       {
           // ...
           "HelloWorld"
       }
       // ...
   }
   ```

### E. Configure Your Project to Load the New Module

When it launches, your project pulls in whichever modules the `dev/<project_assets>/Config/Game.xml` file names — with `Editor.xml` taking that role at Lumberyard Editor startup. Both files are auto-generated and shouldn't be edited by hand.

**To configure your project to load your AZ module**

1. To get your non-gem module picked up by those auto-generated lists, drop the lines below into your `project.json` file (found at `dev/<project_asset_folder>/project.json`):

```
   {
       // ...
       "flavors": {
           "Game": {
               "modules": [
                   "LmbrCentral",
                   "HelloWorld"
               ]
           },
           "Editor": {
               "modules": [
                   "LmbrCentralEditor",
                   "HelloWorld"
               ]
           }
       }
   }
   ```
**Note**
Your project may have no flavors section at all. Where it's missing, Lumberyard falls back to treating the `LmbrCentral` module as `Game` and the `LmbrCentralEditor` module as `Editor`.

1. Sitting in the dev directory, issue the command below from a command prompt.

```
   Bin64\lmbr.exe projects populate-appdescriptors
   ```

That command updates both the `Game.xml` and the `Editor.xml`  files so the `HelloWorld` module shows up in each.

### F. Add the Module's Public Interfaces to Your Project's Include Paths

The final step, making your AZ module's public interfaces reachable to the rest of your project, means telling the project about your module's `include` directory.

**To make your AZ modules public interfaces available to your project**
+ Inside your project's wscript file, adjust the `includes` line so it references your project's include directory, like the example below.

```
  # ...
  includes = [..., bld.Path('Code/Engine/HelloWorld/include')],
  # ...
  ```

## Using the Twitch Chat Gem

### Using the Twitch Chat Gem

Bringing the Twitch Chat Gem into your project gives you a link to the Twitch IRC, so you can engage players through Twitch ChatPlay.

Through Twitch ChatPlay you get chat commands, polls, and surveys that viewers can fire off from inside the Twitch chat channel.

The setup procedure lives in the [Twitch Chat Gem](gem-twitch-chatplay.md) documentation.

### Gem Usage

After the gem is in your project and once your Twitch account and OAuth token are in place, connecting to Twitch IRC and joining a channel is possible from C++, Lua, or Script Canvas.

**Connect to Twitch ChatPlay**
Call `ConnectToChatplay` to open a ChatPlay connection, passing your OAuth token as the 1st argument and your username as the 2nd argument. A confirmation that Twitch is connected then arrives over the `TwitchChatPlayNotificationBus`. To pick up that message, subscribe to this bus from C++ or Lua, or just drop in the Script Canvas node.

**Join a channel**
Call `JoinChannel` to enter a Twitch channel. Where your account holds moderator rights on the channel, the moderator features become available to your ChatPlay connection.

**Game usage**
Below are several ways a ChatPlay connection can be put to work inside your game:
+ React to new subscribers of the channel.
+ Watch the channel's messages and screen them through a [keyword system](#chatplay-keyword-system).
+ Respond to specific keywords.
+ Implement voting using keywords.

Any of these is achievable with a bus call from C++, Lua, or Script Canvas nodes. For sample Lua and Script Canvas usage, browse the `Gems\TwitchChatPlay\Assets` directory.

### Keyword System

With ChatPlay you can scan the messages arriving from Twitch for keywords, and your game can act on them. Keep the following rules and suggestions in mind as you define keywords for your game:

**To create keywords**
The system sets keywords through three functions, the first two of which Script Canvas also exposes. Register any keyword exactly once, picking one of these handlers:

1. **SetKeywordWithDefaultHandler** – Registers a keyword that stays available for the whole session. Its handler is wired automatically to the `TwitchChatPlayNotificationBus`, so triggering the keyword routes messages through that system.

1. **SetKeywordWithFormattedHandler** – Registers a keyword whose result is split apart into separate username and message fields.

1. **SetKeywordWithSpecificHandler** – Attaches a dedicated function that fires whenever its keyword is matched. One handler can cover several keywords, yet distinct keywords can each point at their own handler. As an example, "!vote" might route to a `CountVote` function while "!subscribe" routes to the `PlayFanfare` function.

**To enable or disable keywords**
Toggle keywords on or off with the `ActivateKeywordMatching` command — handy for, say, switching voting on and off at will. When a keyword is no longer needed, drop it with `RemoveKeyword`.

**Choosing and using keywords**
Twitch commonly expresses keywords as `!<keyword> <value>` — for instance, `!vote yes`.

Sticking to this layout keeps your keywords simple, though nothing forces it. Just type your keywords this way and switch the system over to them by setting `UseTwitchPattern` to true.

**Troubleshooting**
When keywords appear unresponsive, confirm that the keywords coming in line up with the keyboard format you picked. Passing the raw messages through, or wiring up a custom handler, can reveal whether players are behaving unexpectedly or whether the built-in keyword matching is simply too narrow for what you need.

## Setting Sequence Properties

### Setting Sequence Properties

The Track View lets you set properties that govern how the track view sequence behaves. You might, for example, switch on **Autostart** so the track view sequence begins playing the instant the game launches.

**To set sequence properties**

1. Within the Track View, pick the sequence in question and click the **Edit Sequence** ![[Image NOT FOUND]] icon.

1. The **Sequence Properties** dialog box lets you set the properties below.
**Scene Properties**
[[See the AWS documentation website for more details]]

1. Once you're finished, click **OK**.

## Color Correction Node

### Color Correction Node

Reach for the **Color Correction** node to alter a scene's CMYK, brightness, contrast, saturation, and hue. Most color correction properties don't ease in smoothly, so it's best to bury the bolder color correction shifts behind cuts or fades between scenes.

**To add a Color Correction node in the Track View**

1. Within the Track View, right-click either the sequence (top node) or the **Director** node in the tree as appropriate, then click **Add Color Correction Node**.

1. Click the matching key found beneath the **ColorCorrection** node.

1. To place a key, double-click the spot you want on its highlighted timeline row. Double-click the green marker, then beneath **Key Properties** type a fitting value into **Value**.

**Note**
To have correction shift dynamically off a variable, lean on the **[Enable Color Correction](enable-color-correction-node.md)** node within the **Script Canvas** editor.

## Adding a Depth of Field Node

### Adding a Depth of Field Node

The **Depth of Field** (DOF) node lends scenes realism by mirroring how a real-world camera behaves. A broad depth of field holds the whole scene in focus, while a shallow depth of field keeps only objects at one set distance from the camera sharp.

**To add a Depth of Field node in the Track View**

1. Within the Track View, right-click the sequence (top node) or the **Director** node in the tree as appropriate, then choose **Add Depth of Field Node**.

1. For each key listed below, click the matching key found beneath the **DepthOfField** node.

1. Double-click to drop the key onto its highlighted timeline row.

1.  Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

**Depth Of Field Node Key Properties**

| Property | Description |
| --- | --- |
| Enable | Turns the depth of field effect on or off. |
| FocusDistance | How far the focus sits from the camera. Positive values land in front of the camera, negative values behind it. |
| FocusRange | How far toward and away from the camera you travel before reaching peak blurriness. This value defaults to twice the FocusDistance value. |
| BlurAmount | The peak blurriness value. |

## Environment Node

### Environment Node

The **Environment** node lets you set the sun's longitude and latitude within a scene.

**To add an Environment node in the Track View**

1. Within the Track View, right-click either the sequence (top node) or the **Director** node in the tree as appropriate, then click **Add Environment Node**.

1. For each key listed below, click the matching key found beneath the **Environment** node.

1. To place a key, double-click the spot you want on its highlighted timeline row. Double-click the green marker, then beneath **Key Properties** type a value into **Value**.

**Environment Node Key Properties**

| Property | Description |
| --- | --- |
| Sun Longitude | Sets the sun's longitude. |
| Sun Latitude | Sets the sun's latitude. |
