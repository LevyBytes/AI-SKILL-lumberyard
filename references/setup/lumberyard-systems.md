# Lumberyard Systems: Lumberyard Systems

<a id="source-lumberyard-systems"></a> <a id="source-lumberyard-systems-1"></a>

These are the major systems that make up Lumberyard and help you build levels inside the editor:
+ [Adding Audio and Sound Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-intro.md)

Sitting between Lumberyard and third-party audio middleware, the audio translation layer (ATL) lets you swap out your audio implementation without disturbing the game logic.

+ [Create and animate characters](../animation/create-and-animate-characters.md)

For complex animation, the character animation system pairs skeletal-based mesh deformation with morph-based vertex deformation. You can produce realistic character movement by playing and blending animation sequences, steering facial expressions, and applying damage effects. Characters can perform scripted movements and use AI navigation.

+ [Create cinematic sequences](../cinematics/create-cinematic-sequences.md)

Cinematics are interactive movie animations. Lumberyard lets you fold cutscenes into your game, and you can attach scripted events so that a run of objects, animations, and sounds fires off in the game. Players can watch them from their own first-person viewpoint or from a third-person one.

+ [Working with component entities](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-intro.md)

For building game elements — lights, cameras, trigger areas, objects — the component entity system offers a modular, intuitive approach. It operates at both the system level and the entity level, drawing on reflection, serialization, event bus (EBus) messaging, fully cascading slices, and drag-and-drop editing of entities and their components inside Lumberyard Editor.

+ [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md)

Gems are packages of code and assets that extend your game projects, such as the ChatPlay and Woodland Asset Collection gems. You pick which gems to fold into a project through the Lumberyard Project Configurator or from the command line.

+ [Creating levels and adding environment effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-intro.md)

A level — also called a world or map — is the space or area open to the player while they work toward a game objective. Its environment takes in lighting, terrain, bodies of water, vegetation, sky, and weather effects.

+ [Materials](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-intro.md)

The **Material Editor** lets you build and apply materials, map textures, dial in opacity and lighting effects, set shader parameters, create vertex deformations, handle tessellation, and more.

+ [Adding particle effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-intro.md)

The particle effects system models explosions, fire, smoke, sparks, water spray, fog, snow, rain, and other such effects.

+ [Script Canvas](../engine-apis/lumberyard-programming-concepts-and-resources/entities-and-components.md)

Build game logic and behaviors with Lumberyard's new visual scripting environment.

+ [Shader Rendering System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-shaders-intro.md)

Lumberyard's physically based rendering (PBR) shaders apply real-world physical rules and properties to describe how arriving light interacts with objects, so object materials read more convincingly across varied lighting conditions.

+ [Twitch ChatPlay System](../twitch/twitch-chat-play-system.md)

The Twitch ChatPlay Gem supplies a flexible framework for crafting custom game interactions between broadcasters and spectators on Twitch, the leading social video platform and community for gamers. It supports chat commands, polls, and surveys that Twitch viewers can set off through the Twitch chat channel.

+ [Creating and Customizing Project User Interfaces](../ui/editor/creating-and-customizing-project-user-interfaces.md)

With the **UI Editor**, you can construct and adjust a game's interface pieces of every kind: images and text, buttons, menus, scroll boxes, and HUDs (heads-up displays).

+ [Create virtual reality projects in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality.md)

Virtual reality (VR) is technology that recreates the gaming environment and simulates the user's presence within it. With VR, players feel as though they're inside the game world as they interact with its environment, characters, and objects. On PC gaming systems, Lumberyard's virtual reality system works with the head-mounted displays (HMD) from Oculus Rift and HTC Vive.

The Lumberyard tools below sit outside the main editor and serve project and game development:
+ [Working with the Asset Pipeline and asset files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-intro.md)

Source art and other assets are converted by the Asset Pipeline into game-ready data tailored to each platform.

+ [Managing Game Projects with Lmbr.exe](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lmbr-exe.md)

`Lmbr.exe` is a command-line tool for handling capabilities, game projects, and gems.

+ [Developing for Android and iOS with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-support-intro.md)

Lumberyard lets you build your games for Android devices — among them the NVIDIA Shield, Samsung Galaxy Note 5, and Motorola Nexus 6 — and for iOS devices running A8 GPUs or newer. Apple's GPU list enumerates these devices.

+ [Create macOS projects in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/osx-intro.md)

Lumberyard lets you build macOS applications.

+ [Creating Lumberyard Executables for Linux](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/linux-intro.md)

Lumberyard supports compiling and deploying the Windows client of a multiplayer project onto a Linux dedicated server.

+ [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md)

The Project Configurator is a standalone application for telling the Waf build system which game projects and assets (gems) to fold into a game build. With it you can create new projects, save active ones, adjust advanced settings, and enable, disable, or create gems.

+ [Profiling, Testing, and Debugging Game Projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/testing-debugging-intro.md)

Lumberyard packs a range of tools for testing builds, profiling performance, and debugging.

+ [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md)

The Waf build system lets you switch among different build pipelines and build only what's required. You can lean on extensions such as automatic project generation, or use a simple GUI to adjust the command-line base system to your project's needs.
