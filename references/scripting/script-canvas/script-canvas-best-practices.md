# Script Canvas Best Practices

<a id="source-script-canvas-best-practices"></a> <a id="source-script-canvas-best-practices-1"></a> <a id="source-use-an-event-driven-approach"></a> <a id="source-use-custom-nodes-to-simplify-your-graphs"></a> <a id="source-be-careful-with-entity-activation-order"></a>

Two habits stand out when working in Script Canvas: lean on an event-driven design, and fold repeated logic into custom nodes so your graphs stay readable.

### Use an Event-Driven Approach

Out of the box, Script Canvas nodes carry no state. That changes once you wire a node to the [TickBus](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-tick-bus.md), which lets a node hold state across ticks. Whenever a node becomes stateful, it falls to the engineer to watch its lifetime and its performance cost.

Within the built-in Script Canvas libraries, the main reason state exists is to pace how a graph runs — the **Delay** node is a good illustration. Even so, leaning on an event-driven style tends to keep both authoring and execution simpler, which is why it is the preferred path.

The recommended route is to surface functionality to Script Canvas via the behavior context, and that holds even for behavior meant only for Script Canvas. Going through the behavior context naturally pushes you toward event-driven patterns built on EBuses. The payoff is modular, loosely coupled behavior that keeps graphs simpler and lets the engine apply its execution optimizations.

### Use Custom Nodes to Simplify Your Graphs

Watch for patterns that users hit often yet that remain awkward to build, then collapse them into custom nodes or better behavior context methods. Pairing custom nodes with EBuses trims graph complexity overall and makes the act of authoring a graph feel more natural. To learn how to author your own nodes, refer to [Creating Custom Nodes in Script Canvas](creating-custom-nodes-in-script-canvas.md).

### Be Careful with Entity Activation Order

Firing events while an entity is still activating can produce results you didn't intend. Activation order across entities isn't guaranteed, so an event raised during activation may miss entities that still needed to handle it. The **On Graph Start** and **On Entity Activated** nodes are especially exposed to this ordering problem, so take care when you dispatch events out of them.

The dependable way to make sure every interested entity is ready before an event arrives is to defer the message onto the tick bus. You do this by routing a **Once** node into the **On Tick** message, as the following image illustrates. With that pattern in place, by the time the message goes out, every entity bound to the script event will receive it.

Illustration: The Once node connected to the On Tick message ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-best-practices.md)).
