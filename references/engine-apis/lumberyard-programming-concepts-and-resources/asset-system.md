# Lumberyard Programming Concepts and Resources

<a id="source-lumberyard-programming-concepts-and-resources-lumberyard-systems-key-lumberyard-terminology"></a> <a id="source-overview"></a> <a id="source-lumberyard-programming-concepts-and-resources"></a> <a id="source-lumberyard-programming-concepts-and-resources-1"></a> <a id="source-asset-system"></a> <a id="source-az-code-generator"></a> <a id="source-building"></a> <a id="source-cloud-canvas"></a> <a id="source-debugging"></a> <a id="source-ebuses"></a>

This topic gives short rundowns of several key Lumberyard programming concepts and resources, with links pointing to fuller coverage.

**Topics**
+ [Asset System](asset-system.md)
+ [AZ Code Generator](asset-system.md)
+ [Building](asset-system.md)
+ [Cloud Canvas](asset-system.md#source-cloud-canvas)
+ [Debugging](asset-system.md)
+ [EBuses](asset-system.md)
+ [Entities and Components](entities-and-components.md)
+ [Gems and AZ Modules](entities-and-components.md)
+ [Input](entities-and-components.md)
+ [Lua](entities-and-components.md)
+ [Networking](entities-and-components.md)
+ [Reflection System](entities-and-components.md)
+ [Script Canvas](entities-and-components.md)
+ [Slices](entities-and-components.md)
+ [C++ Best Practices for Amazon Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cpp-best-practices-lumberyard.md)

### Asset System

To stream and activate assets asynchronously, both Lumberyard Editor and the Lumberyard runtime code rely on the Lumberyard asset system.

For details on using the runtime asset system to pull already-built assets into a live engine instance, see Programming the Lumberyard AZCore Runtime Asset System.

For details on registering a custom asset type with Lumberyard, see Adding an Asset Type to Lumberyard.

For details on writing a builder for custom assets, see Creating a Custom Asset Builder.

### AZ Code Generator

When the shape of the intended code is already known, the AZ Code Generator command-line utility can produce the boilerplate for you. It emits source code — or any data or text — out of source code that has been specially tagged.

For more information, see Automating boilerplate with AZ Code Generator.

### Building

Your Lumberyard projects can be built in *profile* mode, *debug* mode, or *release* mode.

For more information, see Building Lumberyard projects.

### Cloud Canvas

Lumberyard's Cloud Canvas powers connected game features backed by AWS cloud computing. The cloud gems shipped with Lumberyard give you ready-made cloud-connected game features, and the Cloud Gem Framework lets you create your own cloud gems.

For more on programming with Cloud Canvas, see Getting Started with the Cloud Gem Framework.

### Debugging

For testing, profiling, and debugging, Lumberyard supplies a range of programming tools.

For more information, see Profiling, Testing, and Debugging Game Projects.

### EBuses

EBuses, or event buses, are Lumberyard's all-purpose messaging system, handling the dispatch of notifications and the receipt of requests.

Components typically put EBuses to work in two ways: dispatching events through a `notification` bus or servicing requests through a `request` bus. Some components offer one bus type, some offer both, and some offer none at all; either way, the same EBus class covers both bus types. To talk to the engine or to other components in Lumberyard, pull the relevant component's or system's EBus or API header into your code and then call the exposed EBuses. Following this approach, you can substitute your own gem-defined implementations for engine-level system APIs. As one example, swapping in your own EBus handler for Lumberyard's audio system hands you full audio control without recompiling the engine.

For information about EBuses, see Working with the Event Bus (EBus) system.

For information about using EBuses in Lua, see Using EBuses in Lua.
