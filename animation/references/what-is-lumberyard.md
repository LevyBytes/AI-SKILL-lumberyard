# What Is Lumberyard, Customizing Lumberyard Setup Assistant

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: What is Lumberyard?; Customizing Lumberyard Setup Assistant.

## What is Lumberyard?

### What is Lumberyard?

Amazon Lumberyard is a free, cross-platform 3D game engine for building high-quality games, wiring those games into the compute and storage of the AWS Cloud, and reaching fans on Twitch. It frees you to put more hours into crafting great gameplay and growing fan communities, and fewer into the grind of standing up a game engine and running servers.

Everything a professional game developer would look for is here — a full-featured editor, native code performance, and striking visuals. Beyond that, hundreds more ready-to-use features ship with it — networking and cinematics, the **Script Canvas** editor and the **Animation Editor**, audio tools, and plenty besides.

Interested? Want to get started?
+ [Download the latest version of the Lumberyard beta]
+ [Kickstart your learning by watching tutorial videos]
+ [Sign up for and participate in the Amazon Lumberyard forums]

Image from Starter Game. For additional sample projects and levels, see Using Lumberyard sample projects and levels.

### Professional-Grade AAA Engine

Through a thorough, battle-tested toolset and a heavily optimized runtime, Lumberyard helps you craft rich, absorbing, world-class games.

### Beautiful Worlds

Any virtual environment can come alive with Lumberyard's visuals technology. Artists are handed a strong toolbox for producing high-quality visual elements: dynamic global illumination and physically based shaders, particle effects, lifelike vegetation, volumetric fog, and real-time dynamic water caustics. Cinematic touches are within reach too — depth of field, motion blur, color grading, and integrated HDR lens flares.

For more information, see the following topics:
+ [Creating levels and adding environment effects](level-intro.md)
+ [Adding particle effects](particle-intro.md)
+ [Create screen effects](rendering-graphics-screen-effects-intro.md)

### Asset Changes

Lumberyard's Asset Processor gets assets into the engine fast. Save a file into a directory — perhaps exported out of Maya or Photoshop — and on its own the Asset Processor converts that source art into game-ready assets. Should you later edit an asset, Lumberyard spots the change and quietly updates it behind the scenes.

For more information, see Using Asset Processor.

### Component Entities

Composing intricate entities from simpler ones is what the component entity system is built for. Creators drag and drop components to assemble behaviors, tweak component settings live inside the editor, and write Lua scripts to swiftly alter or broaden an entity's behavior. For building and iterating on complex scenes, entities can be bundled into slices. Those slices then feed into still more complex slices, producing a fully cascading prefab system. Change a slice and you can either push those edits out to every instance of it or keep them confined to a single instance.

For more information, see the following topics:
+ [Working with component entities](component-intro.md)
+ [Working with Slices](component-slices.md)

### Compelling Characters

Believable characters and high-fidelity performances are within an artist's reach in Lumberyard. Its character tool, Animation Editor, weaves together animation, attachments, and physics simulations alongside blend shape, blend space, and animation layering.

For more information, see Create and animate characters.

### Robust Networking

With GridMate, Lumberyard brings a sturdy, adaptable networking solution tuned for economical bandwidth use and low-latency communication. Objects can be kept in sync across the network through GridMate's replica framework. Its session management hooks into the major online console services and supports both peer-to-peer and client–server topologies with host migration.

For more information, see Using Lumberyard Networking.

### Real-Time Gameplay Editing

Iterating on gameplay and seeing results at once — without sitting through builds or stepping out of the editor — is what real-time gameplay editing buys you. Lumberyard's Asset Processor converts and optimizes your game assets on the fly, so you can bring in game objects, tune behavior, and play the game you built.

### Modular Gems

The Modular Gems system hands you a library of prebuilt features for kicking off new projects or prototyping ideas in a hurry. It gives you finer say over which technologies make it into your game project. Build your own modular Gems, or draw on the ones shipped with Lumberyard, including physics, multiplayer, "white box" rapid prototyping tools, and more.

For more information, see Add modular features and assets with Gems.

### Wwise LTX

Bundled into Lumberyard is a build of Audiokinetic's advanced, feature-rich sound engine. With it, sound designers and composers can craft rich soundscapes for your games.

For more information, see Adding Audio and Sound Effects.

### Integrated with AWS

Because Lumberyard is woven tightly into AWS, you can ship live and multiplayer games at dramatically lower cost, time, and technical risk. AWS integrations include:

### Amazon GameLift

Amazon GameLift is an AWS service for deploying, running, and scaling session-based multiplayer games. It lets you scale high-performance game servers up or down to track player demand with no extra engineering work.

For more information, see the Amazon GameLift Developer Guide.

### Cloud Canvas

Cloud Canvas is the Lumberyard technology that links your game to Amazon Web Services. Through it you can lean on AWS to add cloud-hosted features and build asynchronous multiplayer games. Because you're using AWS, there's no longer any need to obtain, configure, or run host servers to power connected gameplay.

Live, online game features — a community news feed, daily gifts, in-game notifications — can be stood up in minutes with Lumberyard's Cloud Canvas tool. With cloud gems, you can wire gameplay into AWS services such as Amazon DynamoDB, AWS Lambda, and Amazon S3.

For more information, see Implementing Connected Features with Cloud Canvas.

### AWS SDK for C++

C++ API operations for a wide range of AWS services — Amazon S3, Amazon EC2, Amazon DynamoDB, and more — arrive through the AWS SDK for C++, with coverage across all the major native platforms. Use it to fold AWS components into your game.

For more information, see the AWS SDK for C++.

### Integrated with Twitch

Lumberyard ties into Twitch so you can craft games that connect with Twitch's audience of more than 1.7 million monthly broadcasters and over 100 million monthly viewers.

### Twitch ChatPlay

Lumberyard's Twitch ChatPlay feature lets you create gameplay that reacts to Twitch viewers in real time. You might, for instance, make a game in which viewers vote on outcomes, send power-ups to the players they like, or shift the level according to how many people are watching.

For more information, see Twitch ChatPlay System.

### Free with Source

Lumberyard costs nothing, source code included. You're free to adapt it to your team and your vision for the current project and any future ones. No seat fees, no subscription fees, and no revenue-sharing requirement apply — you pay only for whichever AWS services you decide to use.

For more information, see the Lumberyard Licensing FAQ.

## Customizing Lumberyard Setup Assistant

### Customizing Lumberyard Setup Assistant

To adapt Lumberyard Setup Assistant to your project, edit the `SetupAssistantConfig.json` configuration file, found in the `\lumberyard_version\dev\Tools\LmbrSetup` directory. Whatever you set here takes precedence over the built-in default settings.

If you want sample configuration data to copy and paste into your own `.json` file, see the `SetupAssistantConfig.json.example` file, also in the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

Write your edits to the `SetupAssistantConfig.json` configuration file in the `\lumberyard_version\dev\Tools\LmbrSetup` directory. To confirm your edits are free of syntax errors — a stray missing comma, for instance — run the `SetupAssistantBatch.exe` file, located in the `\lumberyard_version\dev\Tools\LmbrSetup\Win` directory, from a command line window.

### Enabling and Disabling Features

Software and third-party SDKs can be turned on or off to match what your project needs. Within the `SetupAssistantConfig.ini` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory), remove the semicolon from a line to uncomment it and switch off the feature it names.

```
;just uncomment the SDKs you want to disable
;By default every SDK, software, and third-party plugin is enabled
[DisabledSDKS]
;boost="disabled"
;python="disabled"
;maya2013="disabled"
;maya2014="disabled"
;maya2015="disabled"
;max2015="disabled"
;photoshop="disabled"
;mysql="disabled"
```

### Adding New Third-Party SDKs

Beyond turning software and third-party SDKs on or off, you can edit the `SetupAssistantConfig.json` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory) to bring new third-party SDKs into your project configuration.

The `SetupAssistantConfig.json` file loads after the internal configuration file, so any third-party SDK entries you add there override and replace the matching internal entries. That lets you tailor the project configuration without a recompile.

**To add new tasks (capabilities)**

1. Close the Lumberyard Setup Assistant if it happens to be running.

1. Move to the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

1. Edit the `SetupAssistantConfig.json` file to do the following:

1. Add the task(s) to the `Capabilities` section.

1. Revise the third-party SDKs so they carry the right tags.
**Note**
For a sample of how to lay out configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

1. Reopen the Lumberyard Setup Assistant to view your changes.

**To add third-party SDKs**

1. Close the Lumberyard Setup Assistant if it happens to be running.

1. Move to the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

1. Edit the `SetupAssistantConfig.json` file to supply details for your third-party SDKs. See [SDK Fields](#ll-customizing-adding-new-sdks-fields).
**Note**
For a sample of how to lay out configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

1. Reopen the Lumberyard Setup Assistant to view your changes.

**To remove existing third-party SDKs**

1. Close the Lumberyard Setup Assistant if it happens to be running.

1. Move to the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

1. Edit the `SetupAssistantConfig.json` file and add a `remove` entry that reuses the same identifier.
**Note**
For a sample of how to lay out configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

1. Reopen the Lumberyard Setup Assistant to view your changes.

**Note**
When you point to your code directory's destination, you may either use `$CODEFOLDERNAME$` or type the real name. The code directory — where third-party SDKs are expected — is given relative to the SDK root. You could, for example, set `CodeFolderName` to `myGame/A/b/c`.

### SDK Fields

The SDK fields below may be ones you need to fill in.

**identifier**
A one-word, lowercase-only string that uniquely names the SDK.

**remove**
When set to true, it deletes an existing entry. Removing an entry requires both the `remove` and `identifier` fields.

**name**
The SDK's display name. Custom SDKs may take any name, with no language restrictions.

**version**
The SDK's version.

**description**
A short summary of the SDK. Custom SDKs may carry any description, and UTF-8 is supported.

**detailedInstructions**
(Optional) Step-by-step guidance for obtaining and installing the SDK.

**tags**
The tags the SDK belongs to. To have an SDK run the game, for instance, give it the `rungame` tag.

**symlinks**
A list of symlink dictionaries covering every junction (symbolic link) to set up between the `3rdParty` directory and the code base. Each symlink takes this form:
+ `source` – Source directory, relative to the `3rdParty` directory.
+ `destination` – Destination directory, relative to the SDK root.
+ `exampleFile` – A file present in both the source and destination folders that confirms the link is valid.

### Configuring Advanced Settings

In its root element (a dictionary), the `SetupAssistantConfig.json` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory) carries the configuration settings below:

**CodeFolderName**
Where the code directory sits, relative to the `Lumberyardroot.txt` file. Relative paths like `..` and `../..` work (use forward slashes), as do multi-part relative paths such as `code/mycode/stuff`.

**ToolsFolderName**
Where the tools directory sits, relative to the `Lumberyardroot.txt` file. It defaults to `Tools`, though you can give a relative folder such as `../tools`.

**RememberLumberyardRootFolder**
When true, it remembers the Lumberyard root the user browsed to between sessions. When false, it figures out the Lumberyard root automatically from the executable's location. It defaults to false.

**Remember3rdPartyFolder**
When true, it remembers the third-party directory the user browsed to between sessions. When false, it figures out the third-party directory automatically from the executable's location. It defaults to false.

### Customizing the Maya Environment

The Lumberyard Maya plugin lives in the `\Tools\Maya\Plugins` directory, while the MEL and Python scripts live in the `\Tools\Maya\script` directory. To switch on the Maya plugin functionality, Lumberyard Setup Assistant edits `Maya.ENV` and adds the variables your Maya configuration needs.

Should you run your own Maya tools alongside the exporter and pipeline tools Lumberyard supplies, you can use the `SetupAssistantConfig.json` file to feed your project-specific paths into the `MayaEnvironments` tag.

For sample configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

In the example that follows, `$TOOLSFOLDER$` is a macro that gets swapped out for the right tools directory. You may instead use relative paths, taken relative to the game project's root directory that holds `Lumberyardroot.txt`:

```
"MayaEnvironments" :
    [
    {
    "comment" : "an example entry showing how you can add a path to MAYA_PLUG_IN_PATH in maya.env",
    "identifier" : "MAYA_PLUG_IN_PATH",
    "paths" :["$TOOLSFOLDER$/maya/plugins"]
    },
    {
    "comment" : "an example entry showing how you can add paths to MAYA_SCRIPT_PATH in maya.env",
    "identifier" : "MAYA_SCRIPT_PATH",
    "paths" :["%DHTECH_SCRIPT_PATH%\\%DHTECH_GAME_PATH%","%DHTECH_SCRIPT_PATH%\\animation"]
    },
    ],
```

### Updating the Code or Tools Location

Should your project call for relocating the Lumberyard code or tools directory so it no longer lives in a subfolder named `Code` or `Tools` beneath the Lumberyard root, edit the `SetupAssistantConfig.json` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory) to set the new directory location. Make sure that the new directory contains the `Lumberyardroot.txt` file.
