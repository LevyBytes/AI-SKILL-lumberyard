# Creating System Components: Creating System Components, Creating a System Component in a Gem

<a id="source-creating-system-components"></a> <a id="source-creating-system-components-1"></a> <a id="source-creating-a-system-component-in-a-gem"></a>

Within Lumberyard's component entity framework, system components resemble ordinary components. The difference is that they govern how the engine itself behaves rather than how a game entity behaves. As first-class pieces of the game engine, they are folded in deeply and early during initialization. For more information, see [System Components](../../build-tools/system-components/smart-initialization-order.md) in the [AZ Modules](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-modules-intro.md) section.

A system component, like any Lumberyard [component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md), can offer services and can depend on or require the services of other system components. The exact ordering of engine initialization and of system dependencies is something Lumberyard controls precisely.

As you write system components, hold to the usual component-authoring best practices. For instance, your system components ought to make use of the following:
+ [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) to expose their interfaces.
+ [Reflection](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflect-component.md) to serialize and edit settings in the [Advanced Settings dialog of the Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-entities-configuring.md).
+ The same [AZ::Component Functions](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md#component-entity-system-create-component-az-functions) for activation and deactivation.

**Important**
As with game components, system components commonly expose request and notification buses. But since they are global systems, they should not assign IDs to their buses the way game components do. Game developers ought to be able to call into your system's EBuses without ever touching or even being aware of the system entity that houses every system component.

**Topics**
+ [Creating a System Component in a Gem](creating-a-system-component-in-a-gem.md)
+ [Making a Component a System Component](making-a-component-a-system-component.md)

### Creating a System Component in a Gem

Through gems and AZ modules, Lumberyard lets you author your own system components. A gem is just a specialized form of an AZ module. For more information, see [Gems and AZ Modules](../../build-tools/gems-and-az-modules.md). The game code for most Lumberyard titles is arranged into one or more gems. Such gems may hold both system components that hook into the game engine and components meant for game entities.

As you build a system component inside a gem, keep these requirements in mind:
+ The system component has to be returned from your gem's `GetRequiredSystemComponents()` function.
+ Place your `GemNameBus.h` file in the `lumberyard_version\dev\Gems\GemName\Code\Include\GemName\` directory.
+ Place your component source files in the `lumberyard_version\dev\Gems\GemName\Code\Source\` directory.
