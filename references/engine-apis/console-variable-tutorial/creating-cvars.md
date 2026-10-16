# Console Variable Tutorial: Console Variable Tutorial, Creating CVars

<a id="source-console-variable-tutorial"></a> <a id="source-console-variable-tutorial-1"></a> <a id="source-creating-cvars"></a>

This tutorial walks you through editing existing console variables (CVARs) and making new ones. CVARs let you steer many configurable behaviors in Lumberyard, and you can put them to work in your own game too.

**Note**
This short tutorial targets programmers, and most of it is code.

### Creating CVars

**To create a console variable**

1. In your code editor, open `Code\GameSDK\GameDll\GameCVars.h`, the file that declares every game-specific CVar.

1. Find the `SCVars` struct and declare a new variable inside it, as shown below.

```
   struct SCVars
   { 
   	int g_tutorialVar; //add this line
    
   	//... pre-existing code ...
   };
```

That variable you added holds the variable's current value. To hold fractional numbers, add a variable of type `float` instead.

Next you'll register the CVar with the game engine so the console can change its value.

1. In that same `Code\GameSDK\GameDll\GameCVars.cpp` file, find the `InitCVars` function.

```
   void SCVars::InitCVars(IConsole *pConsole)
   {
   	m_releaseConstants.Init( pConsole );
    
   	REGISTER_CVAR(g_tutorialVar, 42, VF_NULL, "This CVar was added using the tutorial on CVars"); //add this line
    
       //... pre-existing code ...
   }
```

1. Give the variable a default value and help text. Initialize it with any value valid for the type it was declared with in the header. In the example above, `42` is the default and there's some help text shown to users.

1. When your game unloads, remember to un-register the variable. In `Code\GameSDK\GameDll\GameCVars.cpp`, find and use the `ReleaseCVars` function, as the next example shows.

```
   void SCVars::ReleaseCVars()
   {
   	IConsole* pConsole = gEnv->pConsole;
    
   	pConsole->UnregisterVariable("g_tutorialVar", true); //add this line
    
   	//... pre-existing code ...
   }
```

1. Once your edits are in, remember to compile your code.
