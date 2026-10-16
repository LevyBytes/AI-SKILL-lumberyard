# Synchronizing Game State Using Scripts: Synchronizing Game State Using Scripts

<a id="source-synchronizing-game-state-using-scripts"></a> <a id="source-synchronizing-game-state-using-scripts-1"></a>

The Lua `ScriptComponent` lets you keep game state synchronized. Getting started with this through the Lua `ScriptComponent` resembles the process for any other component. It boils down to two main steps:

1. Add a `NetBindingComponent` to the definition of whatever entity holds the script and the `ScriptComponent` and whose state you intend to synchronize.

1. Within the script, every property that needs synchronizing has to be tagged for it. See [Network Binding Properties](network-binding-properties.md) in the [Writing Lua Scripts](../scripting/lua/writing-lua-scripts.md) topic for more.

Finish those steps and your game state data ought to synchronize as intended.
