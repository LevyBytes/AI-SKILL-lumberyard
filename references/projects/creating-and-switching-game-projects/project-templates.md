# Creating and Switching Game Projects

<a id="source-creating-and-switching-game-projects-memory-management-global-environment-lighting-fbx-settings-physx-export"></a> <a id="source-overview"></a> <a id="source-creating-and-switching-game-projects"></a> <a id="source-creating-and-switching-game-projects-1"></a> <a id="source-project-templates"></a> <a id="source-empty-template"></a> <a id="source-default-template"></a> <a id="source-creating-a-game-project-in-lumberyard"></a>

| --- |
| This feature is in [preview] release and is subject to change.  |

Use the Project Configurator to create and adjust the options that govern how a game project builds and edits. With it you can do the following:
+ Create a game project
+ Enable or disable gems (code and assets files) for your game project
+ Switch game projects

**Topics**
+ [Project Templates](project-templates.md)
+ [Creating a Game Project in Lumberyard](project-templates.md)
+ [Choosing a Game Project to Open](command-line.md)
+ [Switching Game Projects](command-line.md)

### Project Templates

When you build your game project in the Project Configurator, these templates are available:

### Empty Template

The **Empty** template carries only the bare minimum the editor needs to load and run a game project:
+ **CryLegacy** – Lets the editor and launcher load a game project containing legacy code
+ **Legacy Game Interface** – Lets the editor and launcher load a game project containing legacy game interface code
+ **LyShine** gem – Opens up access to Lumberyard's in-game UI system
+ **Maestro** gem – Opens up access to cinematics features

### Default Template

The **Default** template extends the **Empty** template and switches on the following gems to deliver basic game-development features:
+ **Amazon GameLift** – Gives you the means to use this service and spin up game sessions
+ **Camera** – Bundles a basic camera component for runtime rendering
+ **ChatPlay** – Bundles the interface for firing events off of Twitch chat activity
+ **Cloud Canvas** – Offers visual scripting to back your game's backend with AWS services
+ **Gestures** – Permits gesture-based input such as click/tap, drag, hold, pinch, rotate, and swipe
+ **Http Requestor** – Adds the ability to handle HTTP and HTTPS requests
+ **In-App Purchases** – Delivers the in-app purchasing API for Android and iOS
+ **Input Management Framework** – Turns input into user-defined gameplay events
+ **LyShine** – Opens up access to Lumberyard's in-game UI system
+ **PBS Reference Materials** – Bundles a set of reference materials and texture assets built for physically based shading
+ **Physics Entities** (Legacy) – Supplies physics entity modifiers for simulating physical events
+ **Primitive Assets** – Supplies primitive objects you can manipulate in your level

To view which gems the **Default** template switches on, create a project from it and choose **Enable Gems**.

The **Default** template additionally tosses in a simple level for practicing component and entity manipulation in the editor and experimenting with other assets across a neutral, gray space. Within that level sit a camera, one light, a reflections environment probe, and physics-enabled primitive objects. Those objects are supplied by the [Primitive Assets Gem](../../assets/primitive-assets-gem.md).

**Note**
When creating your game project, we suggest the **Default** template along with its gem set. It gets you designing and developing fast. A few of the template's gems are optional.
For a bare project lacking the optional gems, go with the **Empty** template. It produces a basic project carrying the minimum features needed to begin a game.

### Creating a Game Project in Lumberyard

A game project can be created either through the Project Configurator or from the command line. Creating one also produces:
+ A game gem holding your game-specific code. It's named for your game project and sits in the `MyNewProject\Gem` directory.
+ A Visual Studio solution file specific to your game.

------
