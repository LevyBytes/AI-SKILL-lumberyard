# Lumberyard Programming Concepts and Resources

<a id="source-entities-and-components"></a> <a id="source-gems-and-az-modules"></a> <a id="source-input"></a> <a id="source-lua"></a> <a id="source-networking"></a> <a id="source-reflection-system"></a> <a id="source-script-canvas"></a> <a id="source-slices"></a>

For both game objects and systems, Lumberyard relies on a lightweight entity/component model known as the component entity system. A Lumberyard entity is nothing more than an ID plus a container of components — no behavior is baked into the entity itself. The component model is fine-grained: each component is meant to deliver independent functionality, and game objects are expected to consist of one or more entities each carrying many components. Components in Lumberyard talk to one another through a messaging system called EBuses (covered later); rather than holding references to other entities or their components, you're expected to use EBuses.

A Lumberyard component follows a straightforward lifecycle. Activating an entity triggers `Activate()` on each of its components; deactivating it triggers `Deactivate()` on each. Within `Activate()`, a component gets itself ready, hooks into EBuses, and either allocates resources or requests assets. Within `Deactivate()`, it should let go of every resource and drop its connections to all EBuses. Once deactivated, a component ought to be fully dormant, sitting in roughly the same state it held right after `Init()` ran. The `Init()` function runs only once and lets a component set up its internal state. Keep in mind that a component may be activated and deactivated repeatedly before it is finally deleted — it might, for instance, be deactivated for a while as it streams out.

A component's remaining API operations should come from the EBus it implements.

Components may depend on services, which usually map one-to-one onto EBuses. When a component states that it requires a service, any entity using that component must also include a component that supplies the required services.

Because components are always activated in dependency order, a component can safely assume the services it requires are present at the moment it is activated.

An entity is never permitted to sit in a state where one of its component dependencies is absent, even while authoring. In Lumberyard's editing tools that means a component whose dependencies are missing is actually pulled off the entity and held in a temporary list; once all of its dependencies are available again, the component is put back on the entity.

For more about entities and components, see Programmer's Guide to Entities and Components.

### Gems and AZ Modules

Lumberyard is built to produce applications that are small executables. A Lumberyard application uses a simple application class (`AZ::ComponentApplication`) that reads a manifest — a `gems.json` file — and loads the modules supplying your game's functionality. Those modules are what Lumberyard calls `gems`. The aim is for you to pick a set of gems matching your game's requirements and compile only what you actually need. Lumberyard ships an assortment of prebuilt gems that extend the engine with things like VR, cloud connectivity, and the EMotion FX animation system.

Cloud gems are the gems that add AWS cloud-connected functionality to your game.

When you build a game, your game code and assets end up in one or more gems. Each code gem holds an AZ::Module — a collection of C++ code compiled as a static or dynamic library (a .lib or .dll file) that implements specific initialization functions. That AZ module is the interface Lumberyard uses to lift your gem's contents into the global environment.

Every application carries one entity tied to it, known as the system entity. AZ modules may attach components to this entity before it is activated.

The components attached to the system entity are called system components. They tend to be singleton or manager-style objects that gather or hand out resources to game components and other systems. As with any entity, the system entity must have its dependencies present, so you can assume that whatever systems you depend on are up and available by the time your system component activates.

For information on programming with gems, see Programming with Gems.

For information on creating system components, see Creating System Components.

### Input

Lumberyard delivers independent, extensible, efficient access to input data from the operating systems and devices it supports. Its AZ framework input interface offers abstracted interfaces for OS-specific capabilities such as file I/O and application lifecycle management.

For more information, see Input in Amazon Lumberyard.

### Lua

Lua is a powerful, fast, lightweight scripting language. Using it inside Lumberyard speeds up iteration on your game project: as you build new gameplay and game systems, your changes can run right away, with no need to compile your source.

For more on using Lua in Lumberyard, see Writing Lua Scripts.

### Networking

Built around economical bandwidth use and low-latency communication, Lumberyard's networking system relies on a replica framework to keep objects synchronized across the network, and its session management hooks into the major online console services. It copes with both peer-to-peer and client-server topologies that include host migration, and it backs in-game achievements, leaderboards, and saved games kept in the cloud.

For more information, see Using Lumberyard Networking.

### Reflection System

Lumberyard's reflection system lets you expose runtime code to C++-based objects, to Lumberyard Editor, and to scripting (Lua and Script Canvas). Three reflection contexts serve this purpose: a serialization context, a behavior context, and an edit context.

For more information, see Reflecting Lumberyard Classes, Methods, and EBus Interfaces.

### Script Canvas

Script Canvas is Lumberyard's visual scripting environment.

For information on building your own Script Canvas nodes, see Creating Custom Nodes in Script Canvas.

For information on using the behavior context to expose runtime code to Script Canvas, see Script Canvas and the Behavior Context.

### Slices

Slices give you a practical, powerful way to assemble and manage units of content in Lumberyard. A slice gathers one or more entities, and you can instantiate it as often as you like. Where many engines build content from levels and sublevels, Lumberyard loads content into the engine as slices. Their ability to inherit from one another and to nest makes them strong tools for organizing content.

Much like other prefab or archetype systems, Lumberyard lets you use inheritance to override properties — but with slices you can also add or remove components, or even whole entity hierarchies.

For more information, see Working with Slices.


Prerequisites: [owning Lumberyard Programming Concepts and Resources context](asset-system.md).
