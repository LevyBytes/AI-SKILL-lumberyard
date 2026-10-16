# Key Lumberyard Terminology: Key Lumberyard Terminology

<a id="source-key-lumberyard-terminology"></a> <a id="source-key-lumberyard-terminology-1"></a>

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
