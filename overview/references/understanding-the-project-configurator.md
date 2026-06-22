# Understanding The Project Configurator, Creating Lumberyard Projects, C Best Practices For Amazon Lumberyard, Tracing ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Understanding the Project Configurator; Creating Lumberyard projects; C\+\+ Best Practices for Amazon Lumberyard; Tracing; Use AzCore Standard Containers; Disable Blur; Disable Color Correction; Disable Depth of Field; Disable Directional Blur; Disable Effect Group; Disable Frost; Disable Ghosting; Disable Radial Blur; Disable Rain Drops; Disable Sharpen; Disable Visual Artifacts; Disable Volumetric Scattering; Disable Water Droplets.

## Understanding the Project Configurator

### Understanding the Project Configurator

| --- |
| This feature is in [preview] release and is subject to change.  |

The Project Configurator is the application you use to set the options governing how your game project builds and edits. Keep these changes in mind as you work with it.

**Topics**
+ [Set Default (Active) Project](#configurator-debugging-set-default)
+ [Create a New Project](#configurator-debugging-create-new)
+ [Enable or Disable Gems](#configurator-debugging-enable-disable-gems)
+ [Create a New Gem](#configurator-debugging-create-new-gem)

### Set Default (Active) Project

Setting the default (active) project causes the Project Configurator to update the following files with the information shown:

`lumberyard_version\dev\bootstrap.cfg`
The `sys_game_folder` property names the project the editor and PC launcher will try to load (for instance, `sys_game_folder=SamplesProject`).

`lumberyard_version\dev\_WAF_\user_settings.options`
The `enabled_game_projects` property is a comma-separated list naming one or more projects to pull into a build.

### Create a New Project

Creating a new project in the Project Configurator triggers several things:
+ The Project Configurator builds the new project from the `EmptyTemplate`. That template lives in the `lumberyard_version\dev\ProjectTemplates\EmptyTemplate` directory.
+ Whatever is in `lumberyard_version\dev\ProjectTemplates\EmptyTemplate\code\EmptyTemplate` gets copied into the following directory:

`lumberyard_version\dev\code\NewProjectName`
+ Whatever is in `lumberyard_version\dev\ProjectTemplates\EmptyTemplate` gets copied into the following directory:

`lumberyard_version\dev\NewProjectName`
+ Across both new directories, `EmptyTemplate` is swapped out for your new project's name, covering both file names and file contents.

For more on templates, see [Project Templates](configurator-projects.md#project-configurator-templates).

### Enable or Disable Gems

Enabling or disabling a gem in a project makes the Project Configurator revise the list of enabled gems kept in `lumberyard_version\dev\Game_Project\gems.json`.

For more, see [Enabling Gems](gems-system-using-project-configurator.md).
+ Enabling a gem appends that gem's name to the list in `gems.json`.
+ Disabling a gem strips that gem's name out of the list in `gems.json`.
+ Either enabling or disabling a gem revises the `Editor.xml` and `Game.xml` files. Those live in the `lumberyard_version\dev\Game_Project\Config` directory. They instruct Lumberyard which `.dll` files to load for the gems you choose.
**Note**
The `Editor.xml` and `Game.xml` files change only when you enable or disable gems whose `gem.json` file has `"LinkType":"Dynamic"`. For more, see [Gem JSON File](gems-system-structure.md#gem-json-file).

### Create a New Gem

Using the Project Configurator to create a gem causes the following:
+ The gem template's content (which belongs to the Project Configurator resources and can't be reached directly) is copied into the `lumberyard_version\dev\Gems\Gem_Name` directory.
+ Strings carrying the gem name in the copied content are swapped for your gem's name to produce a valid gem.

For more, see [Creating a Gem](gems-system-gems-creating.md).

## Creating Lumberyard projects

### Creating Lumberyard projects

| --- |
| This feature is in [preview] release and is subject to change.  |

The Project Configurator is a standalone application that tells the Waf build system which game projects and assets ([Gems](gems-system-gems.md)) belong in a game build. Through it you can make new projects, save active ones, set up advanced settings, and enable, disable, or create [Gems](gems-system-gems.md). The same jobs can also be done from a command line using [Lmbr.exe](lmbr-exe.md).

For details on the Waf build system, see [Using the Waf Build System](waf-intro.md). For details on Gems, see [Add modular features and assets with Gems](gems-system-gems.md).

**Note**
The Project Configurator can only run after you've first run [Lumberyard Setup Assistant](lumberyard-launcher-using.md) and closed Lumberyard Editor.

**Topics**
+ [Creating and Switching Game Projects](configurator-projects.md)
+ [Configuring Advanced Settings](configurator-advanced.md)
+ [Understanding the Project Configurator](configurator-how-it-works.md)
+ [Troubleshooting](configurator-debugging.md)
+ [Managing Game Projects with Lmbr.exe](lmbr-exe.md)

## C\+\+ Best Practices for Amazon Lumberyard

### C++ Best Practices for Amazon Lumberyard

The topics below collect a handful of coding patterns Lumberyard's engineers consider good practice for turning out high quality code. Because C++ is so intricate and gets applied across Lumberyard in many forms, read these as recommendations instead of a strict standard.

**Topics**
+ [Memory Management](cpp-best-practices-lumberyard-memory-management.md)
+ [Use AzCore Standard Containers](cpp-best-practices-lumberyard-use-azcore-standard-containers.md)
+ [Tracing](cpp-best-practices-lumberyard-tracing.md)

## Tracing

### Tracing

**Recommended**: When your code needs tracing, reach for the `AZ_*` tracing macros.

**Reason**: The tracing and error-handling routines emit clear, readable messages about the errors they catch. The `AZ_*` tracing functions also pinpoint the spot in the code where each error happened, which makes debugging easier.

The macros in the `AZ_Tracing` family, along with how each one is used, are listed in the table below.

****

| AZ Tracing Macro | Description |
| --- | --- |
| `AZ_A`ssert | Use for critical errors when the program cannot continue. `AZ_Assert` macros print an error message, the file name and line number where the error occurred, and then break program execution. |
| `AZ_E`rror | Use when an obvious error has occurred but the program can continue safely. `AZ_Error` macros print an error message and the file name and line number where the error occurred. In some environments, `AZ_Error` notifies the user that an error has occurred (for example, in a message box or onscreen message). |
| `AZ_W`arning | Use when an error might have occurred. `AZ_Warning` macros print an error message and the file name and line number of the possible error, but take no other action. |
| `AZ_T`racePrintf | Use for informational purposes only. `AZ_TracePrintf` macros print a message but take no other action. |

To inspect the source, look at `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Debug\Trace.*`.

### Suppressing AZ Trace Messages in Unit Tests

Macros are available for muting AZ trace output. As of Lumberyard version 1.21, the AZ Unit Test framework macros that suppress AZ Trace messages were given renamed equivalents. A later release will retire the old macros.

| Old Macro Name | New Macro Name |
| --- | --- |
| `AZ_TEST_START_ASSERTTEST` | `AZ_TEST_START_TRACE_SUPPRESSION` |
| `AZ_TEST_STOP_ASSERTTEST` | `AZ_TEST_STOP_TRACE_SUPPRESSION` |

Although the earlier macros only held back the *`AZ_E`rror* and *`AZ_A`ssert* trace messages, their names suggested that the application would terminate. The replacement macros behave identically but carry names that describe what they actually do far more accurately.

For the source, refer to `lumberyard_version\dev\Code\Framework\AzCore\AzCore\UnitTest\UnitTest.h`.

## Use AzCore Standard Containers

### Use AzCore Standard Containers

**Recommended**: Rather than rolling your own containers, draw on the complete set of AzCore standard containers that Lumberyard ships. Since these containers come with AZ memory allocators already wired in, they cooperate with the AZ memory manager with no extra setup. The set covers the following:

```
array
bitset
deque
fix_unordered_set
fixed_forward_list
fixed_unordered_map
fixed_vector
fixed_list
forward_list
list
map
multimap
multiset
queue
ring_buffer
set
stack
unordered_map
unordered_multimap
unordered_multiset
vector
```

When you work across threads, Lumberyard ships concurrent flavors of `vector`, `map`, `set`, and `fixed`. To browse the source, see `lumberyard_version\dev\Code\Framework\AzCore\AzCore\std\containers`.

**Recommended**: Build your containers by value. Because no `AZStd` container reserves memory while it sits empty, putting one on the heap with `new` is rarely worth doing.

**Recommended**: Hold a container's contents by value. When the container owns contents that were dynamically allocated, keep those contents inside `AZStd` smart pointers.

## Disable Blur

### Disable Blur

Switches off the blur filter.

For turning the effect on, see [Enable Blur](enable-blur-node.md).

**Contents**
+ [Inputs](#disable-filter-blur-node-input)
+ [Outputs](#disable-blur-node-output)

![[disablefilterblurnode, disablefilterblur, disablegaussianblur]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Color Correction

### Disable Color Correction

Switches off the color correction parameters.

For turning the effect on, see [Enable Color Correction](enable-color-correction-node.md).

**Contents**
+ [Inputs](#disable-color-correction-node-input)
+ [Outputs](#disable-color-correction-node-output)

![[disablecolorcorrection, disablecolorcorrectionnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Depth of Field

### Disable Depth of Field

Switches off the depth of field effect.

For turning the effect on, see [Enable Depth of Field](enable-depth-of-field-node.md).

**Contents**
+ [Inputs](#disable-depth-of-field-note-input)
+ [Outputs](#disable-depth-of-field-note-output)

![[disabledofnode, disabledof, disabledepthoffield]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Directional Blur

### Disable Directional Blur

Switches off the directional blur filter.

For turning the effect on, see [Enable Directional Blur](enable-directional-blur-node.md).

**Contents**
+ [Inputs](#disable-directional-blur-note-input)
+ [Outputs](#disable-directional-blur-node-output)

![[disabledirectionalblur, disabledirectionalblurnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Effect Group

### Disable Effect Group

Switches off a particular group of effect settings that had been turned on with the **[Enable Effect Group](enable-effect-group-node.md)** node. The **Group Name** has to be the same name you gave in the **[Enable Effect Group](enable-effect-group-node.md)** node.

For more on effect group files, see [Customizing Post-Processing Effects](effect-groups-customizing-intro.md).

![[disableeffectgroupnode, disableeffectgroup]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Group Name | String | Relative path to the effect group xml file. |

### Outputs

**Outputs**

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect is disabled. |

## Disable Frost

### Disable Frost

Switches off the patches of frost on the screen.

For turning the effect on, see [Enable Frost](enable-frost-node.md).

**Contents**
+ [Inputs](#disable-frost-note-input)
+ [Outputs](#disable-frost-node-output)

![[disablefrost, disablefrostnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Ghosting

### Disable Ghosting

Switches off the ghosting effects.

For turning the effect on, see [Enable Ghosting](enable-ghosting-node.md).

**Contents**
+ [Inputs](#disable-ghosting-note-input)
+ [Outputs](#disable-ghosting-node-output)

![[disableghosting, disableghostingnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Radial Blur

### Disable Radial Blur

Switches off the radial blur effect.

For turning the effect on, see [Enable Radial Blur](enable-radial-blur-node.md).

**Contents**
+ [Inputs](#disable-radial-blur-note-input)
+ [Outputs](#disable-radial-blur-node-output)

![[disableradialblur, disableradialblurnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Rain Drops

### Disable Rain Drops

Switches off the raindrop effects.

For turning the effect on, see [Enable Rain Drops](enable-rain-drops-node.md).

**Contents**
+ [Inputs](#disable-rain-drops-note-input)
+ [Outputs](#disable-rain-drops-node-output)

![[disableraindrops, disableraindropsnode, disableraindrops, disablerain]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Sharpen

### Disable Sharpen

Switches off the sharpen filter.

For turning the effect on, see [Enable Sharpen](enable-sharpen-node.md).

**Contents**
+ [Inputs](#disable-sharpen-note-input)
+ [Outputs](#disable-sharpen-node-output)

![[disablesharpenfilter, disablesharpenfnode, disablesharpen]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Visual Artifacts

### Disable Visual Artifacts

Switches off the visual artifact effects.

For turning the effect on, see [Enable Visual Artifacts](enable-visual-artifacts-node.md).

**Contents**
+ [Inputs](#disable-visual-artifacts-note-input)
+ [Outputs](#disable-visual-artifacts-node-output)

![[disablevisualartifactsnode, disableartifactsnode, disablevisualartiffacts]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Volumetric Scattering

### Disable Volumetric Scattering

Switches off the volumetric effects.

For turning the effect on, see [Enable Volumetric Scattering](enable-volumetric-scattering-node.md).

**Contents**
+ [Inputs](#disable-volumetric-scattering-note-input)
+ [Outputs](#disable-volumetric-scattering-node-output)

![[disablevolumetricscattering, disablevolumetricscatteringnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Disable Water Droplets

### Disable Water Droplets

Switches off the water droplet effects.

For turning the effect on, see [Enable Water Droplets](enable-water-droplets-node.md).

**Contents**
+ [Inputs](#disable-water-droplets-node-input)
+ [Outputs](#disable-water-droplets-node-output)

![[disablewaterdropletsnode, disablewaterdroplets]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect is finished. |

## Disable Water Flow

### Disable Water Flow

Switches off the water flow effects.

For turning the effect on, see [Enable Water Flow](enable-water-flow-node.md).

**Contents**
+ [Inputs](#disable-water-flow-note-input)
+ [Outputs](#disable-water-flow-node-output)

![[disablewaterflow, disablewaterflownode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Automating the Lumberyard Editor with the Python Editor Bindings gem

### Automating the Lumberyard Editor with the Python Editor Bindings gem

A number of Lumberyard Editor tasks are repetitive or easy to automate, and to enable that, Lumberyard can script the editor through Python bindings into the underlying editor implementation. The **PythonEditorBindings** gem turns these bindings on, and you reach them through a Python 3 library embedded inside the editor. You can use a Python REPL from an in-editor console, or pass the editor a launch argument that loads and runs a Python script as it boots.

### Enable editor automation

To switch editor automation on, select the **PythonEditorBindings** gem for your project and then rebuild the editor. The Python bindings don't require any particular configuration (debug, profile, release) to work. Because a gem you pick for your project is what enables the bindings, be sure that gem is turned on for *every* project you plan to automate.

**Important**
To use the editor bindings, your Lumberyard installation has to be set up so it can build the editor and tools. See [Running Lumberyard Setup Assistant](lumberyard-launcher-using.md) for details.

### Use editor automation

The simplest on-ramp to editor automation is the REPL built into the Lumberyard Editor, where you can experiment with a few commands. Open it by selecting **Tools** > **Other** > **Python Console**. The Python console opens in a fresh editor view that gives you a console showing Python output, the REPL input, and a complete reference of the commands on offer. Reach that reference by selecting the **?** icon at the lower-right of the console.

You can also pull up a set of available scripts, samples for common editor tasks among them, by selecting **Tools** > **Other** > **Python Scripts**. Where these scripts live depends on their scope. Scripts scoped to just your project sit in the `lumberyard_install\dev\Editor\Scripts` directory, while scripts intended to ship alongside a gem sit at `lumberyard_install\dev\Gems\gem\gemname\Editor\Scripts`.

The event bus (EBus) system is the main driver behind editor automation. Before you dig into the editor bindings, get comfortable with the EBus basics from [Working with the Event Bus (EBus) system](ebus-intro.md). To read up on some of the specific busses the editor automation system uses, look over the [Python Editor Bindings gem examples](editor-automation-examples.md).

## Customizing Post\-Processing Effects

### Customizing Post-Processing Effects

Lumberyard ships with post-processing effects that can sharpen your game's graphics and lighting and ease how one effect blends into the next, among them color correction, bloom, and depth of field.

Tune effects by setting their parameters through XML files with the **Script Canvas** editor or Lua scripts, where you can also assemble prioritized groups of effect parameters and turn them on or off.

Effect groups additionally let you specify the following:
+ Curves that blend one effect into the next so the change reads as gradual rather than abrupt
+ A hold setting that keeps the group active until something turns it off
+ Strength that scales according to how far away the camera sits

**Note**
Adding a brand-new effect calls for modifying Lumberyard, whereas adding a new effect group does not.

**Topics**
+ [Post Effect Group XML Files](effect-groups-xml-files.md)
+ [Enabling and Disabling Effect Groups](effect-groups-enabling-disabling.md)
+ [Specifying a Blend Curve for Smooth Effect Transitions](effect-groups-transitions.md)
+ [Setting Effect Strength Based on Camera Distance](effect-groups-strength-camera-distance.md)
+ [Using the Screen Fader Effect](effect-groups-screen-fader-effect.md)

## Specifying a Blend Curve for Smooth Effect Transitions

### Specifying a Blend Curve for Smooth Effect Transitions

Smooth transitions between effects come from a blend curve, which you define with the `BlendIn` and `BlendOut` tags.

Below is a sample XML file in which the `BlendIn` and `BlendOut` tags have been added:

```
<PostEffectGroup priority="1" hold="1">
    <Effect name="SunShafts">
        <Param name="RaysAmount" floatValue="0.2"/>
    </Effect>
    <BlendIn curve="smooth">
        <Key time="0" value="0"/>
        <Key time="0.5" value="1"/>
    </BlendIn>
    <BlendOut curve="smooth">
        <Key time="0" value="1"/>
        <Key time="0.5" value="0"/>
    </BlendOut>
</PostEffectGroup>
```

**Priority**
Sets the degree to which these effects take precedence over lower-priority values.

**Hold**
Governs the timing of the `BlendIn` and `BlendOut` curves and whether the effect group ends up active or inactive.
**Valid values**:
`0` = Plays the `BlendOut` curve immediately after the `BlendIn` curve finishes playing; when the `BlendOut` curve plays, the effect group is disabled
 `1` = Plays the `BlendIn` curve; when the BlendIn curve plays, the effect group fully overrides lower priority values until the effect group is explicitly disabled

**Curve**
The curve types you can choose are smooth, linear, and step. Leaving the curve attribute unset makes it fall back to smooth. A curve accepts as many keyframes as you like.
Default curve value: smooth
Valid key time values: smooth, linear, step

**Key time**
Valid values: `0 – 1` (seconds)

## Post Effect Group XML Files

### Post Effect Group XML Files

Launching Lumberyard Editor triggers an automatic load of the effect group at `lumberyard_version\dev\Engine\Libs\PostEffectGroups\Default.xml`. Every available effect, along with each parameter's default value, lives in that `Default.xml` file. Feel free to change those defaults and to copy sections out of `Default.xml` into your own custom effect groups.

**Example**

```
<PostEffectGroup priority="1" hold="1">
    <Effect name="Global">
        <Param name="User_Brightness" floatValue="0.5"/>
    </Effect>
</PostEffectGroup>
```

**Priority**
A non-negative integer that establishes ordering. Higher numbers win over lower ones. When several enabled effect groups share a priority value, whichever was enabled most recently takes precedence.
Default value: `0` (for Time of Day and Script Canvas nodes that set effects)
Valid values: `0 - 999`

**Hold**
Controls whether an effect persists until you turn it off deliberately.
Default value: `0`
Valid values: `0`=effect is disabled after blending is complete | `1`=effect remains enabled until explicitly disabled

For your own custom effect groups, add a directory called `\PostEffectGroups` beneath `/Engine/Libs`. The post effect group XML files can then be loaded from any valid path.

## Enable Blur

### Enable Blur

Turns on the blur filter, which relies on Gaussian blur.

For turning the effect off, refer to [Disable Blur](disable-blur-node.md).

**Contents**
+ [Inputs](#enable-blur-node-input)
+ [Outputs](#enable-blur-node-output)

(Figure: enablefilterblurnode, enablefilterblur)

**Example**

(Figure: Use the Enable Blur node to blur the screen for your game.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of blurring. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
