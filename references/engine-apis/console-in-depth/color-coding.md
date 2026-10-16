# Console in Depth

<a id="source-console-in-depth"></a> <a id="source-console-in-depth-1"></a> <a id="source-color-coding"></a> <a id="source-console-variables"></a> <a id="source-registering-new-console-variables"></a> <a id="source-accessing-console-variables-from-c"></a> <a id="source-adding-new-console-commands"></a> <a id="source-console-variable-groups"></a>

The console is the user-interface system that processes console commands and console variables. It also prints log messages and keeps a history of input and output.

### Color coding

Color coding in the game console works through the color indices 0..9 prefixed by a `$` character. The code itself stays hidden in the text the console prints. Plain log messages routed through the `ILog` interface can push text to the console.

```
This is normal $1one$2two$3three and so on
```

Above, one shows up red, two green, and three (along with everything after it) blue.

### Console Variables

Console variables offer an easy way to surface variables the user can change without hassle — either typed into the console at runtime or supplied as a command-line argument before the application starts.

The [Command Line Arguments] article covers how to work with command-line arguments in more detail.

In the code base, console variables usually go by `CVar`.

### Registering new console variables

For an integer- or float-based console variable, expose a C++ variable as a console variable using the `IConsole::Register()` function.

To declare a new string console variable, call the `IConsole::RegisterString()` function.

### Accessing console variables from C++

The `ICVar` interface exposes console variables. Fetch that interface with the `IConsole::GetCVar()` function.

The fastest way to read a console variable's value is to go straight to the C++ variable bound to the console variable proxy.

### Adding New Console Commands

Extending the console with new console commands is straightforward. Implement a new console command in C++ as a static function matching the `ConsoleCommandFunc` type. The `IConsoleCmdArgs` interface delivers this console command's arguments.

The code below sketches the skeleton of a console command:

```
static void RequestLoadMod(IConsoleCmdArgs* pCmdArgs);

void RequestLoadMod(IConsoleCmdArgs* pCmdArgs)
{
  if (pCmdArgs->GetArgCount() == 2)
  {
	 const char* pName = pCmdArgs->GetArg(1);
	 // ...
  }
  else
  {
	 CryLog("Error, correct syntax is: g_loadMod modname");
  }
}
```

This code registers the command with the console system:

```
IConsole* pConsole = gEnv->pSystem->GetIConsole();
pConsole->AddCommand("g_loadMod", RequestLoadMod);
```

### Console Variable Groups

Console variable groups give you a handy way to push predefined settings across several console variables in one shot.

In the code base, these usually go by `CVarGroup`. A console variable group can change other console variables, letting you assemble larger hierarchies.

**Warning**
Cycles in the assignments go undetected and may crash.
