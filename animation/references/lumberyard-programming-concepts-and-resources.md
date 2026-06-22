# Lumberyard Programming Concepts And Resources, Lumberyard Systems, Key Lumberyard Terminology

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Lumberyard Programming Concepts and Resources; Lumberyard Systems; Key Lumberyard Terminology.

## Lumberyard Programming Concepts and Resources

### Lumberyard Programming Concepts and Resources

This topic gives short rundowns of several key Lumberyard programming concepts and resources, with links pointing to fuller coverage.

**Topics**
+ [Asset System](#lumberyard-programming-concepts-asset-system)
+ [AZ Code Generator](#lumberyard-programming-concepts-az-code-generator)
+ [Building](#lumberyard-programming-concepts-building)
+ [Cloud Canvas](#lumberyard-programming-concepts-cloud-canvas)
+ [Debugging](#lumberyard-programming-concepts-debugging)
+ [EBuses](#lumberyard-programming-concepts-ebuses)
+ [Entities and Components](#lumberyard-programming-concepts-entities-and-components)
+ [Gems and AZ Modules](#lumberyard-programming-concepts-gems-and-modules)
+ [Input](#lumberyard-programming-concepts-input)
+ [Lua](#lumberyard-programming-concepts-lua)
+ [Networking](#lumberyard-programming-concepts-networking)
+ [Reflection System](#lumberyard-programming-concepts-reflection)
+ [Script Canvas](#lumberyard-programming-concepts-script-canvas)
+ [Slices](#lumberyard-programming-concepts-slices)
+ [C++ Best Practices for Amazon Lumberyard](cpp-best-practices-lumberyard.md)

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

### Entities and Components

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

## Lumberyard Systems

### Lumberyard Systems

These are the major systems that make up Lumberyard and help you build levels inside the editor:
+ [Adding Audio and Sound Effects](audio-intro.md)

Sitting between Lumberyard and third-party audio middleware, the audio translation layer (ATL) lets you swap out your audio implementation without disturbing the game logic.

+ [Create and animate characters](char-intro.md)

For complex animation, the character animation system pairs skeletal-based mesh deformation with morph-based vertex deformation. You can produce realistic character movement by playing and blending animation sequences, steering facial expressions, and applying damage effects. Characters can perform scripted movements and use AI navigation.

+ [Create cinematic sequences](cinematics-intro.md)

Cinematics are interactive movie animations. Lumberyard lets you fold cutscenes into your game, and you can attach scripted events so that a run of objects, animations, and sounds fires off in the game. Players can watch them from their own first-person viewpoint or from a third-person one.

+ [Working with component entities](component-intro.md)

For building game elements — lights, cameras, trigger areas, objects — the component entity system offers a modular, intuitive approach. It operates at both the system level and the entity level, drawing on reflection, serialization, event bus (EBus) messaging, fully cascading slices, and drag-and-drop editing of entities and their components inside Lumberyard Editor.

+ [Add modular features and assets with Gems](gems-system-gems.md)

Gems are packages of code and assets that extend your game projects, such as the ChatPlay and Woodland Asset Collection gems. You pick which gems to fold into a project through the Lumberyard Project Configurator or from the command line.

+ [Creating levels and adding environment effects](level-intro.md)

A level — also called a world or map — is the space or area open to the player while they work toward a game objective. Its environment takes in lighting, terrain, bodies of water, vegetation, sky, and weather effects.

+ [Materials](mat-intro.md)

The **Material Editor** lets you build and apply materials, map textures, dial in opacity and lighting effects, set shader parameters, create vertex deformations, handle tessellation, and more.

+ [Adding particle effects](particle-intro.md)

The particle effects system models explosions, fire, smoke, sparks, water spray, fog, snow, rain, and other such effects.

+ [Script Canvas](script-canvas-intro.md)

Build game logic and behaviors with Lumberyard's new visual scripting environment.

+ [Shader Rendering System](mat-shaders-intro.md)

Lumberyard's physically based rendering (PBR) shaders apply real-world physical rules and properties to describe how arriving light interacts with objects, so object materials read more convincingly across varied lighting conditions.

+ [Twitch ChatPlay System](chatplay-intro.md)

The Twitch ChatPlay Gem supplies a flexible framework for crafting custom game interactions between broadcasters and spectators on Twitch, the leading social video platform and community for gamers. It supports chat commands, polls, and surveys that Twitch viewers can set off through the Twitch chat channel.

+ [Creating and Customizing Project User Interfaces](ui-editor-intro.md)

With the **UI Editor**, you can construct and adjust a game's interface pieces of every kind: images and text, buttons, menus, scroll boxes, and HUDs (heads-up displays).

+ [Create virtual reality projects in Lumberyard](virtual-reality.md)

Virtual reality (VR) is technology that recreates the gaming environment and simulates the user's presence within it. With VR, players feel as though they're inside the game world as they interact with its environment, characters, and objects. On PC gaming systems, Lumberyard's virtual reality system works with the head-mounted displays (HMD) from Oculus Rift and HTC Vive.

The Lumberyard tools below sit outside the main editor and serve project and game development:
+ [Working with the Asset Pipeline and asset files](asset-pipeline-intro.md)

Source art and other assets are converted by the Asset Pipeline into game-ready data tailored to each platform.

+ [Managing Game Projects with Lmbr.exe](lmbr-exe.md)

`Lmbr.exe` is a command-line tool for handling capabilities, game projects, and gems.

+ [Developing for Android and iOS with Lumberyard](mobile-support-intro.md)

Lumberyard lets you build your games for Android devices — among them the NVIDIA Shield, Samsung Galaxy Note 5, and Motorola Nexus 6 — and for iOS devices running A8 GPUs or newer. Apple's GPU list enumerates these devices.

+ [Create macOS projects in Lumberyard](osx-intro.md)

Lumberyard lets you build macOS applications.

+ [Creating Lumberyard Executables for Linux](linux-intro.md)

Lumberyard supports compiling and deploying the Windows client of a multiplayer project onto a Linux dedicated server.

+ [Project Configurator](configurator-intro.md)

The Project Configurator is a standalone application for telling the Waf build system which game projects and assets (gems) to fold into a game build. With it you can create new projects, save active ones, adjust advanced settings, and enable, disable, or create gems.

+ [Profiling, Testing, and Debugging Game Projects](testing-debugging-intro.md)

Lumberyard packs a range of tools for testing builds, profiling performance, and debugging.

+ [Using the Waf Build System](waf-intro.md)

The Waf build system lets you switch among different build pipelines and build only what's required. You can lean on extensions such as automatic project generation, or use a simple GUI to adjust the command-line base system to your project's needs.

## Key Lumberyard Terminology

### Key Lumberyard Terminology

New to Lumberyard? The list below introduces its key terms and concepts. For fuller descriptions and procedures, follow the linked topics.

**Actor**
An actor is an entity you create to stand in for the characters in your game. To drive your actor's movements, attach the **Anim Graph**, **Character Physics**, **Lua Script**, and **Actor** components to that entity. The **Actor** component surfaces nodes that Lumberyard draws on for animation, and you handle those nodes in the **Animation Editor** to assemble the motion sets that define a character's motions (run, walk, idle, and so on).

**Example Actor**
The entity sitting in the Lumberyard Editor viewport has an **Actor** component attached.

For more information, see Create and animate characters.

**Asset Builder API**
The Asset Builder API is the interface for building custom asset types. Through it, you author a custom asset and register it in the asset pipeline, and Asset Processor then handles that asset like any other file (turning a `.tif` file into a `.dds` file, for example) so it's usable in Lumberyard. The Asset Builder API lets you tap into every benefit of the asset pipeline, including Asset Processor and the **Asset Browser**.
For more information, see Creating a Custom Asset Builder.

**Asset Processor**
This background-service utility watches for changes to your source files and pushes any changes into the cache. Swap an existing mesh asset for a newer version, for instance, and Asset Processor catches and processes that change on your behalf.

**Example Importing Assets**
As you import assets into your game project, Asset Processor spots the change automatically and processes them.

For more information, see Working with the Asset Pipeline and asset files.

**AZ Code Generator**
This command-line utility takes a tagged source code file and produces a text, data, or code file. AZ Code Generator works through a set of existing C++ source and/or header files and emits the intermediate data as JSON, then feeds that data to a series of templates that lay out the format of the generated code.
You might, for example, use AZ Code Generator to build a component you can then use in the **Entity Inspector**.

**Example AZ Code Generator Process**

For more information, see Automating boilerplate with AZ Code Generator.

**Behavior Context**
Use the Behavior Context to reflect runtime code, making it reachable from scripting languages such as Lua or from scripting environments such as Lumberyard's **Script Canvas** editor. The bindings it provides invoke runtime C++ code.

**Dedicated Server Build**
This Lumberyard build option produces a minimal Waf build of your project meant purely for gameplay. You can deploy this configuration to run as a local server or host it on AWS, and your Lumberyard dedicated server can rely on Amazon GameLift to handle your multiplayer queues.
For more information, see Creating Dedicated Servers.

**Entity**
An entity is a game object made up of a unique ID and a container. It holds one or more components that supply functionality — add a **Mesh** component to an entity, for instance, to give it visual geometry, like a door or a tree for your game.

**Example Entities and Components**
The **Entity Outliner** shows your entities, and the **Entity Inspector** shows the components attached to a given entity.

For more about entities and components, see Working with component entities.

**Event Bus System**
Event buses (EBuses) make up an all-purpose communication system through which Lumberyard sends notifications and takes in requests. Being configurable, they fit a wide variety of use cases — an EBus might, for instance, flag an event to other parts of the engine, like a change to a component's configuration.
You can tap the event bus system by adding a component to an entity, by making a call in C++, or by including the API header.
For more information, see Working with the Event Bus (EBus) system.

**GameLift**
Amazon GameLift is an AWS service for hosting server-based games, scaling servers up or down, letting players connect, and providing matchmaking. The GameLift gem can be switched on for Lumberyard.
For more information, see Using Amazon GameLift and GameLift Gem.

**Gem**
Gems are reusable packages of code and assets that you can add to, change in, or remove from a Lumberyard game. A gem is a module built on the AZ Module system. Enable gems for your game to pull in extra assets and code — switch on the Rain gem, for instance, and you can attach the **Rain** and **Snow** components to your entities. Gems can be enabled across other game projects or shared with other developers, and Lumberyard builds them with the Waf build system. Some gems are required by Lumberyard.
Cloud gems are Lumberyard gems that bring AWS cloud-connected functionality to a game. For more information, see Cloud Gems.
For more information, see Creating a Gem.

**Example Gems**
The Project Configurator lets you enable gems for your game project.

**GridMate Networking System**
GridMate is Lumberyard's networking library for hosting multiplayer gameplay over client-server or peer-to-peer architectures. Enable the Multiplayer gem to bring this library, along with the NetBindable interface, into your project.
For more information, see Using Lumberyard Networking and Multiplayer Gem.

**Slice**
A slice is a set of configured entities saved as a single unit in a reusable asset. Use slices to bundle entities and other slices for reuse, editing, creating, and spawning many entities together as a group. Your project can put a slice to work much the way you once used prefabs and layers in earlier Lumberyard versions.
Slices hold entities — their components and properties included — and may also hold instances of other slices. Nesting slices without flattening the hierarchy is a capability that's unique to Lumberyard.

**Example Slice**
**Simple_JackLocomotion** is a slice holding two entities, **Jack** and **Camera**. You'll find it in the Samples Project.

For more information, see Working with Slices.

**Virtual File System (VFS)**
Built for non-PC platforms, this system handles game assets so they can be live-reloaded. On demand, the virtual file system pulls and loads your assets straight off your development machine, sparing you from sending the entire level or game to the device in advance and letting you skip asset deployment to a target device altogether. Make a change on your development machine and live reloading refreshes the asset automatically, both in Lumberyard Editor and on the target device.
Suppose your game is running on an iOS device and you alter an asset — Asset Processor will then lean on the virtual file system to push the refreshed asset across from your development machine onto the iOS device.
For more information, see Live Reloading and VFS and Serving assets over the Virtual File System (VFS).
