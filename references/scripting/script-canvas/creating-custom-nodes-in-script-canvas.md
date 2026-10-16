# Creating Custom Nodes in Script Canvas

<a id="source-creating-custom-nodes-in-script-canvas-script-canvas-debugging-creating-gameplay-with-script-canvas-managing-script-canvas-variables"></a> <a id="source-overview"></a> <a id="source-creating-custom-nodes-in-script-canvas"></a> <a id="source-creating-custom-nodes-in-script-canvas-1"></a>

Script Canvas is built on the [behavior context](../../engine-apis/reflection-and-serialization/behavior-context/classes.md). Exposing functionality through behavior context bindings is the preferred approach, since anything bound there becomes reachable from any behavior-context-aware scripting solution, Lua included. That said, when you need functionality unique to Script Canvas or a tailored visual scripting experience, the Script Canvas custom node API is available.

A gem that ships custom Script Canvas nodes has to declare a dependency on the Script Canvas Gem and set up Waf so the nodes compile. By contrast, anything you reflect through the behavior context needs no such dependency.

To keep things lean, custom nodes lean on [Automating boilerplate with AZ Code Generator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-intro.md) along with boilerplate code, which cuts the complexity and frees you to concentrate on the node's actual behavior.

How AZ Code Generator handles Script Canvas is shown in the diagram below.

Illustration: AZ Code Generator and Script Canvas ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes.md)).

During **Step 1**, AZ Code Generator reads `MyNode.h` and hunts for code generation tags (the source lives at `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\CodeGen\CodeGen.h`). Once that pass finishes, it emits a file named `MyNode.generated.h`.

**Note**
Be sure to include `MyNode.generated.h` within `MyNode.h`, so that the preprocessor macro emitted by AZ Code Generator gets resolved by C++ during Step 3.

In **Step 2**, AZ Code Generator runs over `MyNode.h` a second time, this round producing a `.cpp` file.

**Note**
You also need to include `MyNode.generated.cpp` within `MyNode.cpp`. Doing so lets the generated code compile with access to every `#include` declaration present in `MyNode.cpp`.

By **Step 3**, AZ Code Generator has finished and the build proceeds normally. `MyNode.cpp` compiles successfully as long as all the generated files came out correct.

**Topics**
+ [Script Canvas Tags for AZ Code Generator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-az-code-generator-tags.md)
+ [Dynamic Data Slots](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-dynamic-data.md)
+ [Extendable Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-extendable.md)
+ [Implementing Node Behavior](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-implementing-behavior.md)
+ [Creating Custom Script Canvas Nodes in a Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-gem.md)
+ [Node Libraries](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-node-libraries.md)
+ [Node Contracts](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-node-contracts.md)
