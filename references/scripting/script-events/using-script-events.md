# Using Script Events

<a id="source-using-script-events-script-events-best-practices-using-script-events-in-lua-using-script-events-in-script-canvas-"></a> <a id="source-overview"></a> <a id="source-using-script-events"></a> <a id="source-using-script-events-1"></a> <a id="source-prerequisites"></a>

Lumberyard's scripting model is built on event-driven thinking. Instead of reaching straight into an entity or its components for data, you pass information back and forth through events, keeping the parties loosely coupled and letting them act independently.

Scripts, much like entities and components, lean on events to talk to one another — and those are what we call script events.

You can author script events in either the Asset Editor or Lua, and the events you define are available to be sent or received from both Script Canvas and Lua. Within Script Canvas, dropping in nodes lets you send or receive script events. An event fired from Script Canvas can be picked up in Lua, and the reverse holds too: an event fired from Lua can be picked up in Script Canvas.

### Prerequisites

Script events require the **Script Events** gem to be turned on for your project. For guidance on turning gems on, see Enabling Gems.

**Topics**
+ Prerequisites
+ Creating Script Events in Script Canvas
+ Using Script Events in Script Canvas
+ Using Script Events in Lua
+ Script Events Best Practices
