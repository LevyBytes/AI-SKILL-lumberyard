# Synchronizing Animation Graphs Example: Getting Input from the Player

<a id="source-getting-input-from-the-player"></a>

For this example, the keyboard inputs (keystrokes) below from the user govern the sync state of the primary and secondary graphs along with the firing of the gun. The actual value passed into the input system and on to Lua script is the Event Value Multiplier.

****

| Keystroke | Description | Event Value Multiplier |
| --- | --- | --- |
| 1 | Turns on sync mode. | 1 |
| 2 | Turns off sync mode (off by default). | -1 |
| S | Fires the gun. | 1 |
| D | Stops the gun from firing. | -1 |

For capturing these inputs, the example attaches [Input](../../engine-apis/lumberyard-programming-concepts-and-resources/entities-and-components.md) components to both the robot entity and the gun entity.

Working with the Input component requires that you turn on the [Input Management Framework](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-input.md) gem along with the [Starting Point Input](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-starting-point-input.md) gem for your project. The Input Management Framework turns input into gameplay events you define yourself. The Starting Point Input gem reads hardware input and produces input events from it, among them `pressed`, `released`, and `held`.

Every Input component points to an `.inputbindings` file. An `.inputbindings` file ties a collection of inputs to an event, and those inputs may originate from a mouse, keyboard, game controller, and the like. Lumberyard Editor's **Input Bindings Editor** lets you author an input bindings file. For more information, see [Working with the Input Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/working-with-the-input-component.md).

**Getting Keyboard Input to Control Graph Synchronization**
In this example, an Input component sits on the gun entity. That Input component relies on a `synctest.inputbindings` asset to map keyboard inputs **1** and **2** onto the `SyncControl` event. The `SyncControl` event governs the sync mode, which decides whether the gun fires alongside the robot.

The image below presents the matching input bindings within the **Input Bindings Editor**.

`Illustration: Sample input bindings asset for sync control in the Input Bindings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-28.png)`

**Getting Keyboard Input to Control Shooting**
The robot's Input component relies on a `syncgun.inputbindings` asset to map keyboard inputs **S** and **D** onto the `ShootControl` event. The `ShootControl` event governs the firing of the gun.

The image below presents the matching input bindings within the **Input Bindings Editor**.

`Illustration: Sample input bindings asset for shoot control in the Input Bindings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-29.png)`


Prerequisites: [owning Synchronizing Animation Graphs Example context](add-required-components.md).
