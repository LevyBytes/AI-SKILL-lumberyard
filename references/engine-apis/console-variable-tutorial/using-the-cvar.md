# Console Variable Tutorial: Using the CVar

<a id="source-using-the-cvar"></a>

Now you can change the value of the CVar you made through code, the console, and `.cfg` files.

**From code**
To reach the variable's value in your game code, go through the `g_pGameCVars` pointer, as shown next.

```
int myTutorialVar = g_pGameCVars->g_tutorialVar;
```

**From the console**
To set the cvar's value from the console, use `cvar_name=cvar_value`. The example below sets the `g_tutorialVar` console variable to 1337.

```
g_tutorialVar = 1337
```

**From .cfg files**
You can also override a CVar's default value from one of the `.cfg` files. Each time a CVar is given a value, the prior one is thrown away, so the final assignment wins.

The list below gives the initialization order for console variables.

1. The value set in `GameCVars.cpp` where `REGISTER_CVAR` appears. (Changing it here means recompiling.)

1. The value set in the `system.cfg` file.

1. The value set in the user's `user.cfg` file.

1. Any value assigned while the game runs.

**Tip**
To change an existing CVar's default without compiling, add a line to `system.cfg` that overrides the default.


Prerequisites: [owning command, object or section context](creating-cvars.md).
