# Gpu Cloth Simulation With Nvidia Cuda, Building Game Assets For Macos Games, Permissions Metadata For Resource Definitions, Configuring The Physx System ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: GPU cloth simulation with NVIDIA CUDA; Building Game Assets for macOS Games; Permissions Metadata for Resource Definitions; Configuring the PhysX System; Creating Collision Layers and Groups Programmatically; PhysX World Programming Notes; Platform development in Lumberyard; Creating and Using Annotations; Using the Profiler for CPU Usage; Profiler.

## GPU cloth simulation with NVIDIA CUDA

### GPU cloth simulation with NVIDIA CUDA

This feature is in preview release and is subject to change.

On Windows 10, the **NVIDIA Cloth** gem can use **NVIDIA CUDA**. Once CUDA is enabled for cloth, the simulation shifts from the CPU onto the GPU. That hands the GPU's full compute power to running larger numbers of more elaborate cloth instances while freeing the CPU for everything else.

For more information about NVIDIA CUDA, visit the [ NVIDIA CUDA] portal.

**Contents**
+ [GPU cloth simulation requirements](#lumberyard-cuda-requirements)
+ [Installing NVIDIA CUDA Toolkit with Setup Assistant](#lumberyard-cuda-setup)
+ [Enable NVIDIA CUDA for cloth simulation](#lumberyard-cuda-enable)
+ [Releasing your project with NVIDIA CUDA](#lumberyard-cuda-release)

### GPU cloth simulation requirements
+ Microsoft Windows 10
+ NVIDIA CUDA Toolkit 10.1.168 or newer
+ NVIDIA graphics card with CUDA support - Visit the [ NVIDIA CUDA GPU] support portal for information.
+ NVIDIA driver version 418.96 or newer - The latest driver version is recommended.

### Installing NVIDIA CUDA Toolkit with Setup Assistant

Setup Assistant can handle installing the NVIDIA CUDA Toolkit. Look for the install link on the **Install Software** page, within the **Optional software** group.

1. Run Setup Assistant.

1. Pick **Install Software** and scroll to the **Optional software** group.

1. Pick **Get it** next to **NVIDIA CUDA Toolkit**.
![[CUDA Toolkit installation in Amazon Lumberyard.]]

1. A browser opens to the NVIDIA CUDA Toolkit Download page. Follow that page's prompts to grab the toolkit build that matches your system.

1. Launch the NVIDIA CUDA Toolkit installer and step through its prompts using Express installation.
**Note**
Should the NVIDIA CUDA Express install fail, try the following:
Rerun the installer, this time choosing **Custom Installation**, and select only these items: **CUDA Development Compiler** and **CUDA Runtime Libraries**.
Bring the graphics card driver up to the newest version and try the install again.
On a laptop, the vendor's graphics-card drivers may not work with CUDA, so check the manufacturer's site for the latest drivers.

1. Press the **refresh** button in the top-right corner of **Lumberyard Setup Assistant**. When the NVIDIA CUDA Toolkit is found, it shows as **Installed**.

### Enable NVIDIA CUDA for cloth simulation

Running cloth simulation on the GPU through NVIDIA CUDA means configuring and rebuilding your project, then switching on NVIDIA CUDA in your PC configuration file.

1. Through Project Configurator, add the **NVIDIA Cloth Gem** to your project.

1. Configure your project with this command.
**Note**
Launch a fresh command prompt and go to `lumberyard_version\dev\` before running the commands below. Don't reuse an already-open command prompt.

```
   lmbr_waf configure
   ```

1. Confirm in the output that NVIDIA CUDA was detected.

` [INFO] Detected NVIDIA CUDA SDK at: C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v10.1 `

1. Build your project with this command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

1. Append the line below to the `system_windows_pc.cfg` file in `lumberyard_version\dev\`.

`cloth_EnableCUDA = 1`

1. Launch Lumberyard Editor, which also starts the Asset Processor in the background.

1. Confirm the NVIDIA Cloth Gem is simulating cloth on the GPU by watching for this line in the game log or the editor console output:

`NVIDIA NvCloth Gem using GPU (CUDA) for cloth simulation`

### Releasing your project with NVIDIA CUDA

Your release builds run fine on end users' PCs without the NVIDIA CUDA Toolkit being installed.

Cloth simulations move to the GPU automatically whenever a CUDA-compatible GPU is present. Without such a GPU, the simulation falls back to the CPU.

For more information about release builds, see [Building Lumberyard projects](game-build-intro.md).

## Building Game Assets for macOS Games

### Building Game Assets for macOS Games

This feature is in preview release and is subject to change.

Building a macOS game with Lumberyard begins with building the assets bundled into the application. Every built asset lands in the `cache` folder of your Lumberyard installation. Build the Samples Project, for instance, and its assets are written to the `lumberyard_version\dev\cache\SamplesProject\osx_gl` directory. That first Samples Project asset build can run as long as an hour, though later incremental changes typically process nearly at once.

**Note**
After editing your game in Lumberyard Editor on your PC, you have to move the refreshed assets over to your Mac by whatever method you like — source control, for example. For information, see [Using the Perforce Plugin with Lumberyard](setting-up-lumberyard-perforce-plugin.md).

**To build macOS game assets on your Mac**

1. On the Mac, shut down every running Asset Processor instance.

1. Open the `bootstrap.cfg` file (found in the `lumberyard_version/dev` directory) and set `sys_game_folder` to **SamplesProject** (or whichever project you intend to build), then save.

1. Open the `AssetProcessorPlatformConfig.ini` file (found in the `lumberyard_version/dev` directory), uncomment `osx_gl=enabled` by deleting the leading semicolon, and comment out `pc=enabled` by adding a leading semicolon. Save the file.

1. From a command line window, go to the `lumberyard_version/dev/BinMac64` directory and launch Asset Processor (either the GUI or batch build) to process and build your game assets.

## Permissions Metadata for Resource Definitions

### Permissions Metadata for Resource Definitions

To decide what permissions a policy should hold, the `Custom::AccessControl` resource hunts for Cloud Canvas permissions metadata attached to resource definitions within resource group stacks. In the example that follows, metadata on the `Messages` resource lets the `SayHello` AWS Lambda function write items into an Amazon DynamoDB table, and metadata on the `SayHello` resource lets players call the `SayHello` Lambda function.

```
...

"Messages": {
    "Type": "AWS::DynamoDB::Table",
    "Properties": {
        "AttributeDefinitions": [
            {
                "AttributeName": "PlayerId",
                "AttributeType": "S"
            }
        ],
        "KeySchema": [
            {
                "AttributeName": "PlayerId",
                "KeyType": "HASH"
            }
        ],
        "ProvisionedThroughput": {
            "ReadCapacityUnits": { "Ref": "ReadCapacityUnits" },
            "WriteCapacityUnits": { "Ref": "WriteCapacityUnits" }
        }
    },
    "Metadata": {
        "CloudCanvas": {
            "Permissions": [
                {
                    "AbstractRole": "SayHello",
                    "Action": "dynamodb:PutItem"
                }
            ]
        }
    }
},

"SayHello": {
    "Type": "AWS::Lambda::Function",
    "Properties": {
        "Description": "Example of a function called by the game to write data into a DynamoDB table.",
        "Handler": "main.say_hello",
        "Role": { "Fn::GetAtt": [ "SayHelloConfiguration", "Role" ] },
        "Runtime": { "Fn::GetAtt": [ "SayHelloConfiguration", "Runtime" ] },
        "Code": {
            "S3Bucket": { "Fn::GetAtt": [ "SayHelloConfiguration", "ConfigurationBucket" ] },
            "S3Key": { "Fn::GetAtt": [ "SayHelloConfiguration", "ConfigurationKey" ] }
        }
    },
    "Metadata": {
        "CloudCanvas": {
            "Permissions": [
                {
                    "AbstractRole": "Player",
                    "Action": "lambda:InvokeFunction"
                }
            ]
        }
    }
},

...
```

The `lmbr_aws` command line tool is what you use to administer permissions metadata across the resource definitions inside a resource group's `resource-template.json` file. For more, see Permission Metadata Management.

### Properties

Every Cloud Canvas `Permission` metadata object may carry the following properties.

### See Also

For the wider picture on Cloud Canvas Resource Manager security, consult Understanding the Resource Manager Security System.

## Configuring the PhysX System

### Configuring the PhysX System

You can configure the PhysX gem per project for your game. Those settings are stored in your project's `lumberyard_version\dev\project_name\default.physxconfiguration` file. If you run a version control system, keep this file under it.

To set up PhysX, use the **PhysX Configuration** tool.

**To open the PhysX Configuration tool**
+ From Lumberyard Editor, open **Tools**, **PhysX Configuration**.

**Topics**
+ Global Configuration
+ Collision Layers
+ Collision Groups
+ Debugger Configuration
+ PhysX World Programming Notes

## Creating Collision Layers and Groups Programmatically

### Creating Collision Layers and Groups Programmatically

The collision layers and groups API lives in the `Collision.h` and `CollisionBus.h` headers. The example include statements below show how to pull them in.

```
// Main API
#include <AzFramework/Physics/Collision.h>

// Bus API
#include <AzFramework/Physics/CollisionBus.h>

// For the rest of the examples:
using namespace AzFramework;
using namespace Physics;
```

For the source code, see the `lumberyard_version\dev\Code\Framework\AzFramework\AzFramework\Physics\Collision.*` files.

### Retrieving Layers and Groups

The `layer(`*layer_name*`)` and `group(`*group_name*`)` methods let you fetch instances of collision layers and groups that you set up in Lumberyard Editor. They look up the definitions made in the **PhysX Configuration** tool. When no collision layer matches the name, the default layer (`0`) comes back.

```
CollisionLayer layer("MyLayer");
CollisionGroup group("MyGroup");
```

A bus also works for looking up layers and groups, as shown here:

```
CollisionLayer layer;
CollisionRequestBus::BroadcastResult(layer, &Physics::CollisionRequests::GetCollisionLayerByName, layerName);
CollisionGroup group;
CollisionRequestBus::BroadcastResult(group, &Physics::CollisionRequests::GetCollisionGroupByName, groupName);
```

### Creating Collision Groups in Code

Beyond the predefined collision groups you build in Lumberyard Editor, code lets you create collision groups at runtime. That comes in handy when the layers involved aren't known ahead of time and so the group has to be defined while the game runs.

The example below builds a collision group at runtime holding an `Enemy` layer and a `Tree` layer. It covers the case where which tree and which enemy are involved isn't known before gameplay begins.

```
CollisionLayer layer1("Enemy"), layer2("Tree");
CollisionGroup group = AzFramework::Physics::CollisionGroup::None;
group.SetLayer(layer1, true);
group.SetLayer(layer2, true);
```

When every layer needed to assemble the collision group is on hand at once, overloaded operators work too, as in this example:

```
CollisionGroup group = CollisionLayer("Layer1") | CollisionLayer("Layer2") | CollisionLayer("Layer3");
```

## PhysX World Programming Notes

### PhysX World Programming Notes

A physics object can only be simulated while it lives within a world. Running more than one world serves purposes such as these:
+ Previewing the outcome of an action in the original world. As an example, the second world could display the state of a block tower five seconds after it gets toppled in the first world.
+ Isolating a group of objects you'd rather keep separate from the main world. For instance, the motion of items hanging off a player's belt could be simulated on their own.
+ Working around the hardware or software ceiling on one big world. Splitting that world into several smaller ones and shifting objects between them produces the appearance of one large world.

Within `ActionGame`, the PhysX gem spins up a world on its own using the default ID `AZPhysicalWorld`. Every object lands in this world by default and is simulated on each frame. The relevant source lives here: `lumberyard_version\dev\Gems\CryLegacy\Code\Source\CryAction\ActionGame.*`)

### World ID

An ID of type `AZ::Crc32` addresses each world the PhysX gem creates. That ID is what you pass to reach the `WorldRequestBus`.

When the game holds just one world, reach `WorldRequestBus` through `BroadcastResult`, like this:

```
// Single world setup
RayCastHit choose;
WorldRequestBus::BroadcastResult(choose, &WorldRequests::RayCast, request);
```

For a game with several worlds, switch to `EventResult` and supply the world ID, as shown here:

```
// Multiple world setup
RayCastHit choose;
WorldRequestBus::EventResult(choose, AZ_CRC("AZPhysicalWorld"), &WorldRequests::RayCast, request);
```

**Note**
A game that spins up several worlds is responsible for tracking which objects go into each one.

### Step Constants

Step constants on `Physics::WorldSettings` are configurable at the moment `PhysXWorld` is created. See [World Configuration](physx-configuration-global.md#physx-configuration-global-world) for more.

## Platform development in Lumberyard

### Platform development in Lumberyard

Get to know the platforms Lumberyard supports, what each one demands, and how to test, build, and ship your project on them. Beyond Windows, Lumberyard targets the iOS and Android mobile platforms, macOS, and dedicated Linux servers. Building for and running on virtual reality headsets is covered here too. The documentation walks through design considerations across all of these platforms, building and deploying, and advice on debugging and troubleshooting. Every platform also carries documentation tied to its own particular needs.

**Topics**
+ [Developing for Android and iOS with Lumberyard](mobile-support-intro.md)
+ [Create virtual reality projects in Lumberyard](virtual-reality.md)
+ [Create macOS projects in Lumberyard](osx-intro.md)
+ [Creating Lumberyard Executables for Linux](linux-intro.md)

## Creating and Using Annotations

### Creating and Using Annotations

****
Released as a preview, Profiler may still change.

Within Profiler, annotations give you a handy way to call out per-frame log information drawn from your application's captured data. Once you understand how Profiler handles annotations, you can adjust your application so they show up in Profiler.

**Topics**
+ [Using Annotations](#profiler-annotations-using)
+ [Creating Annotations](#profiler-annotations-creating)
+ [Viewing Annotations in Trace Messages Profiler](#profiler-annotations-creating-trace-messages-profiler)

### Using Annotations

In the Lumberyard Profiler tool, annotations mark the frames in your capture that carry attached log information. They start out turned off.

**To use annotations**

1. Switch annotations on in the Lumberyard Profiler tool by clicking **Configure Annotations**:
![[Configure Annotations]]
![[Configure Annotations dialog box]]

Inside the **Configure Annotations** dialog box you'll find the available annotations alongside their display colors. To learn how to create annotations for your application, see [ Creating Annotations](#profiler-annotations-creating).

1. Selecting an annotation in the dialog box drops a marker and a same-colored line into the channel display. You might need to scroll sideways to spot the marker.
![[Annotation marker]]

1. Hover the pointer over an annotation marker to reveal the details of the annotations on that frame. IP addresses are redacted in the example image.
![[Annotation content]]

### Creating Annotations

To make an annotation, you drop a line or two of C++ logging code into your application. That added code tells Lumberyard's logging system to fold the logging information you name into your capture. Lumberyard then converts those logged messages into annotations on your behalf. After that, clicking **Configure Annotations** in Profiler is where you pick which system's annotations get shown (**GridMate** or **MultiplayerProject**, for instance).

To make an annotation, drop a line of C++ code such as the following into your application:

```
AZ_TracePrintf("GridMate","Connection %s => %s (%s) (Connections=%d!\n")
```

Here the first parameter is the trace's window (that is, system) — `GridMate` in this case — and the second is the trace content that appears as the annotation.

This example yields the annotation text below:

`GridMate - Connection <IP_Address>|64090 => <IP_Address>|57455 (Client) (Connections=1)! `

Profiler renders that text like so:

![[Annotation display in Profiler]]

### Alternatives to `AZ_T`racePrintf

Rather than `AZ_TracePrintf`, your code can call `AZ_Error` or `AZ_Warning`, whichever matches the severity you're after. `AZ_TracePrintf` logs a message every time but ranks lowest in terms of inspection concern.

Here is an example using `AZ_Error`:

```
if (networkTableContext.ReadValue(elementIndex,forcedDataSetIndex))
{
    AZ_Error("ScriptComponent",forcedDataSetIndex >= 1 && forcedDataSetIndex <= ScriptComponentReplicaChunk::k_maxScriptableDataSets,"Trying to force Property (%s) to an invalid DataSetIndex(%i).",scriptProperty->m_name.c_str(),forcedDataSetIndex);
    if (forcedDataSetIndex >= 1 && forcedDataSetIndex <= ScriptComponentReplicaChunk::k_maxScriptableDataSets)
    {
        networkedTableValue.SetForcedDataSetIndex(forcedDataSetIndex);
    }
}
else
{
    AZ_Error("ScriptComponent",false,"Trying to force Property (%s) to unknown DataSetIndex. Ignoring field.", scriptProperty->m_name.c_str());
}
```

In this example, an annotation gets created if either error condition is hit.

### Viewing Annotations in Trace Messages Profiler

The Trace Messages profiler offers another way to verify your annotations are in place.

Over in the Profiler **Logging** channel, the **Trace messages** profiler details icon — once clicked — reveals which logging systems are active right now:

![[Trace messages details icon]]

The **Trace messages** profiler instance lists every trace message produced from the capture's start through the frame you're analyzing. The oldest message sits at the top and the newest at the bottom:

![[Trace messages details view]]

The **Window Filter** narrows things to a particular system, and the **Message Filter** narrows to the message text you care about.

The example below, filtered on "GridMate", displays the message produced by the line of code added to the application:

![[Trace messages filtered details view]]

## Using the Profiler for CPU Usage

### Using the Profiler for CPU Usage

****
As a preview release, Profiler remains open to change.

The CPU profiler collects statistics on how long a function or method ran, the number of times it ran, what called it, and the share of a frame it consumed. You can roll this up into a systemwide picture of usage, or zero in on individual systems by filtering for particular threads.

**To use the CPU profiler**

1. Open the CPU profiler's detail view by clicking the **Detailed Profiling Information** icon on the **CPU** profiler instance.
![[CPU details icon]]

The CPU details view is built from a CPU-usage graph, a toolbar, and a per-frame tree of the calls that were made. Every call in the tree view matches the color of its corresponding line on the graph:
![[CPU details view]]

1. Rest your mouse on a graph line to identify the call it stands for and to read the graph's specific value near the cursor.
![[Using the CPU graph]]

1. Double-click a tree row to toggle that row's line graph on or off.
![[Double-click a row to show or hide its graph]]

### Understanding the Tree View

A call hierarchy of profiler log points (known as *hooks*) is what the CPU profiler tree view shows. When a profiler hook stays active during another call, it appears nested under the first one. The hooks behave like a stack: whichever hook was pushed last becomes the parent of the hook pushed before it. The tree view carries the following information:

**Function**
The declaration of the function in which this profiler data point originated.

**Comment**
A message you define yourself to tell apart distinct events occurring within one function.

**Excl. Time (Micro)**
(Exclusive time) Microseconds spent inside this function alone, leaving out any functions it calls.

**Incl. Time (Micro)**
(Inclusive time) Microseconds spent inside this function together with the functions it calls.

**Excl. Pct**
(Exclusive percent) Exclusive time given as a share of the whole run time.

**Incl. Pct**
(Inclusive percent) Inclusive time given as a share of the whole run time.

**Calls**
The number of calls to this function.

**Child Time (Micro)**
The time, in microseconds, that functions that were called by this function took to execute.

**Total Time (Micro)**
A running total of the time, in microseconds, that was spent inside of this function.

**Child Calls**
How many functions this function called.

**Total Calls**
The running total of how many times this function was called.

**Thread ID**
The thread on which this function was executed

### Controlling the Display

The toolbar gives you control over how the captured CPU data is presented:

![[CPU graph toolbar]]

**Hide Selected**
Hides the graph for whichever rows are selected in the tree view.

**Show Selected**
Shows the graph for whichever rows are selected in the tree view.

**Hide All**
Hides the graph for every row in the tree view.

**Show All**
Shows the graphs for every row in the tree view.

**Invert**
Shows graphs for the tree-view rows that are currently hidden and hides those that are currently showing.

**Expand Tree**
Opens up every row in the tree-view hierarchy.

More options sit on the toolbar's right side:

![[CPU graph toolbar, right]]

**All Threads**
The thread selector decides which threads show up in the tree view and the graph:

![[Thread selector]]

**Incl. Time**
This selector sets what the displayed time means.

![[Time selector]]
+ **Incl. Time** – (Inclusive time) The time spent in this function inclusively.
+ **Excl. Time** – (Exclusive time) The time spent in this function exclusively.
+ **Calls** – The number of times this function was called in the frame.
+ **Acc. Time** – (Accumulated time) The total amount of time spent in this function up to the frame being analyzed.
+ **Acc. Calls** – (Accumulated calls) – The total number of times this function was called up to the frame being analyzed.

***<number>* Frames**
This selector sets how many frames of history the graph shows:

![[Frame count selector]]

**Delta**
An unused option.

**Autozoom**
While on, holds the graph at roughly the same zoom level (the number of frames shown) as the graph updates.

**Flat View**
Collapses the tree of function calls (strips out the hierarchical indentation), as shown here:

![[Flat View]]

## Profiler

### Profiler

****
This tool ships as a preview and is liable to change.

Profiler is a Lumberyard tool for capturing, saving, and analyzing network, CPU, and VRAM usage statistics. The saved data lets you study network usage frame by frame, correct network-bandwidth problems, and tune your game's performance.

Profiler relies on GridHub to capture data. Launching Profiler starts GridHub automatically as a background support process. For more about GridHub, see [Using GridHub](gridhub-intro.md).

**Topics**
+ [Profiler Tutorial](profiler-using.md)
+ [Creating and Using Annotations](profiler-annotations-creating-and-using.md)
+ [Using Profiler for Networking](network-profilers.md)
+ [Using the Profiler for CPU Usage](profiler-cpu.md)
+ [Using Profiler for VRAM](profiler-vram.md)
+ [Using GridHub](gridhub-intro.md)
