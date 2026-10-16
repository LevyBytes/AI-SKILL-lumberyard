# Script Canvas and the Behavior Context

<a id="source-script-canvas-and-the-behavior-context-script-canvas-node-reference-set-time-setting-daytime-atmospheric-effects-"></a> <a id="source-overview"></a> <a id="source-script-canvas-and-the-behavior-context"></a> <a id="source-script-canvas-and-the-behavior-context-1"></a>

**Topics**
+ [The Light Component and Script Canvas](the-light-component-and-script-canvas.md)
+ [Objects: The PhysicsComponent Example](objects-the-physics-component-example.md)
+ [Displaying EBus Event Parameter Names in Script Canvas Nodes](displaying-ebus-event-parameter-names-in-script-canvas-nodes.md)
+ [Common Programming Problems](common-programming-problems.md)

By way of the behavior context, Script Canvas lets you surface runtime code inside a visual authoring environment. Alongside this topic, we'd also suggest reading the [Programmer's Guide to Entities and Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-intro.md) and [Behavior Context](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflection-behavior-context.md).

How Script Canvas and the behavior context relate in Amazon Lumberyard is laid out in the code architecture diagram below.

Illustration: Script Canvas code architecture ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).

The core Script Canvas code compiles as a static library linked into both the dependent gem and the editor gem. That keeps the run-time code footprint down to the bare minimum needed to run a Script Canvas graph, while letting the Script Canvas Editor Gem hold all the code that authoring and developing such graphs demands.

Script Canvas is built to draw on behavior context reflection and to reach the same objects and [EBus](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) that Lua can. Going through the behavior context means there's no Script Canvas–specific code for you to write. Even so, it matters that the way your code is reflected to the behavior context stays sensible in a visual scripting setting.

Using the behavior context for Script Canvas brings these upsides:
+ Anything exposed through the behavior context is reachable from Lua too (and from any other scripting solution bound to the behavior context).
+ Decoupled, event-driven programming styles become easier to adopt thanks to the EBus system.
+ Script Canvas can tap any functionality exposed to the behavior context, even functionality originating in other gems — so reflecting code to the behavior context lets gems extend Script Canvas.
+ Once gems are reflected to the behavior context, there's no longer any reason to wire gem dependencies into Script Canvas.
