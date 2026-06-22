# Enable Color Correction, Enable Depth Of Field, Enable Directional Blur, Enable Effect Group ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Enable Color Correction; Enable Depth of Field; Enable Directional Blur; Enable Effect Group; Enable Frost; Enable Ghosting; Enable Radial Blur; Enable Rain Drops; Enable Sharpen; Enable Visual Artifacts; Enable Water Droplets; Enable Water Flow; HDR Settings; Illuminance and Auto Exposure Key; Adding Custom Game Icons; Building Lumberyard projects; Cloud Canvas Gem; Cloud Canvas Cloud Gems.

## Enable Color Correction

### Enable Color Correction

Applies color correction settings. Through this node you can dial in a scene's CMYK, brightness, contrast, saturation, and hue. Since most color correction properties don't update smoothly, masking any heavier color correction shifts behind cuts or scene fades is a good idea.

Color correction can also be applied from the Track View. See [Color Correction Node](cinematics-track-view-nodes-color-correction.md).

For turning the effect off, refer to [Disable Color Correction](disable-color-correction-node.md).

**Contents**
+ [Inputs](#enable-color-correction-node-input)
+ [Outputs](#enable-color-correction-node-output)

(Figure: enableeffectcorrection)

**Example**
Here, **Saturation** is set to `2.0`.

(Figure: Use the Enable Color Correction node to change colors for your screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Cyan | Number | Adjusts cyan to enhance the color of the scene. |
| Magenta | Number | Adjusts magenta to enhance color of the scene. |
| Yellow | Number | Adjusts yellow to enhance color of the scene. |
| Luminance | Number | Adjusts luminance to enhance the color of the scene. |
| Brightness | Number | Adjusts brightness to enhance light and darkness of the scene. |
| Contrast | Number | Adjusts contrast to enhance the bias of highlights and shadows of the scene. |
| Saturation | Number | Adjusts saturation to enhance the color intensity of the scene. |
| Hue | Number | Adjusts hue to enhance the color globally. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Depth of Field

### Enable Depth of Field

Sets up the depth of field (DOF) effect, letting you govern distance, range, and amount. Reach for this node to lend scenes realism by mimicking how an actual camera behaves. A broad depth of field keeps the whole scene in focus, while a shallow one sharpens only objects sitting at a particular distance from the camera.

For turning the effect off, refer to [Disable Depth of Field](disable-depth-of-field-node.md).

Depth of field can also be applied from the Track View. See [Adding a Depth of Field Node](cinematics-track-view-nodes-dof.md).

**Contents**
+ [Inputs](#enable-depth-of-field-note-input)
+ [Outputs](#enable-depth-of-field-node-output)

(Figure: enabledepthoffieldnode, enabledepthoffield)

**Example**

(Figure: Use the Enable Depth of Field node to simulate focusing like a camera.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Focus Distance | Number | Distance the focus is from the camera. Positive values are in front of the camera while negative values are behind the camera. |
| Focus Range | Number | Distance toward and away from the camera until maximum blurriness is reached. |
| Blur Amount | Number | Maximum blurriness value. |
| CoC Scale | Number | Sets the circle of confusion scale when a cone of light in a specific area appears unfocused or blurry. For example, a cone of light from a lens focuses on a specific point, but the light does not appear in perfect focus.   This is also known as the blur circle of a blur spot. |
| Center Weight | Number | Sets the central samples weight. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Directional Blur

### Enable Directional Blur

Puts a directional blur filter into effect. Switching on this node first requires the `r_MotionBlur` console variable to be enabled. See [Using the Console Window](console-intro.md) for further detail.

For turning the effect off, refer to [Disable Directional Blur](disable-directional-blur-node.md).

**Contents**
+ [Inputs](#enable-directional-blur-note-input)
+ [Outputs](#enable-directional-blur-node-output)

(Figure: enabledirectionalblur, directionalblurnode)

**Example**

(Figure: Use the Enable Directional Blur node to enable blur effects at a specific angle on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Direction | Vector2 | Indicates the direction and strength of the blur, in the screen space. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Effect Group

### Enable Effect Group

Switches on a particular set of effect settings that live in an `xml` file.

**Note**
Effect group `xml` files that carry the **fadeDistance** parameter require the **[Apply Effect Group At Position](apply-effect-group-at-position-node.md)** node.

For turning the effect off, refer to [Disable Effect Group](disable-effect-group-node.md).

To read more about effect group files, see [Customizing Post-Processing Effects](effect-groups-customizing-intro.md).

**Contents**
+ [Inputs](#enable-effect-group-node-input)
+ [Outputs](#enable-effect-group-node-output)

(Figure: enableeffectgroup, enableeffectgroupnode)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node |
| Group Name | String | Relative path to the effect group xml file. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect starts. |

## Enable Frost

### Enable Frost

Puts patches of frost onto the screen.

For turning the effect off, refer to [Disable Frost](disable-frost-node.md).

**Contents**
+ [Inputs](#enable-frost-note-input)
+ [Outputs](#enable-frost-node-output)

(Figure: enablefrost, enablefrostnode)

**Example**

(Figure: Use the Enable Frost node to enable frost on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of frost. Default value: `0` |
| Center Amount | Number | Amount of frost at the center of the screen. Default value: `1` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Ghosting

### Enable Ghosting

Adds a ghosting effect, layering and blurring earlier frames over one another.

For turning the effect off, refer to [Disable Ghosting](disable-ghosting-node.md).

**Contents**
+ [Inputs](#enable-ghosting-note-input)
+ [Outputs](#enable-ghosting-node-output)

(Figure: enableghosting, enableghostingnode)

**Example**

(Figure: Use the Enable Ghosting node to add blurriness as you move the camera.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Strength of the ghosting effect. Default value: `0` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Radial Blur

### Enable Radial Blur

Switches on the radial blur filter centered on a chosen 2D point on the screen. Using this feature first requires the `r_MotionBlur` console variable to be enabled. See [Using the Console Window](console-intro.md) for further detail.

For turning the effect off, refer to [Disable Radial Blur](disable-radial-blur-node.md).

**Contents**
+ [Inputs](#enable-radial-blur-node-input)
+ [Outputs](#enable-radial-blur-node-output)

(Figure: enableradialblurnode, enableradialblur)

**Example**

(Figure: Use the Enable Radial Blur node to add blur radius on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of blurring. Default value: `1` |
| Screen Position | Vector2 | Screen position of the center of the blur. Default value: (`0.5`, `0.5`) This is the center of the screen. |
| Radius | Number | Blurring radius. Default value: `1` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Rain Drops

### Enable Rain Drops

Puts raindrops onto the screen.

For turning the effect off, refer to [Disable Rain Drops](disable-rain-drops-node.md).

**Contents**
+ [Inputs](#enable-rain-drops-note-input)
+ [Outputs](#enable-rain-drops-node-output)

(Figure: enableraindrops, enableraindropsnode)

**Example**

(Figure: Use the Enable Rain Drops node to enable raindrops falling on the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Enables raindrops. A value of `0` disables raindrops. Default value: `1` |
| Spaw Time Distance | Number | Sets the spawn time distance for the raindrops.  Default value: `0.35` For example, a value of `0.35` means the node waits at least `0.35` seconds between drops. |
| Size | Number | Specifies the raindrop size. Default value: `5.0` |
| Size Variation | Number | Sets raindrops variation. Default value: `2.5` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Sharpen

### Enable Sharpen

Puts a sharpen filter into effect. Supplying a negative value blurs the screen instead.

For turning the effect off, refer to [Disable Sharpen](disable-sharpen-node.md).

**Contents**
+ [Inputs](#enable-sharpen-note-input)
+ [Outputs](#enable-sharpen-node-output)

(Figure: enablesharpennode, enablesharpen)

**Example**

(Figure: Use the Enable Sharpen node to sharpen the game details.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of sharpening. Default value: `1` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Visual Artifacts

### Enable Visual Artifacts

Recreates the look of vintage television sets, including grain, vsync, and interlacing. You can confine the effect to a texture mask or let it cover the whole screen.

For turning the effect off, refer to [Disable Visual Artifacts](disable-visual-artifacts-node.md).

**Contents**
+ [Inputs](#enable-visual-artifacts-note-input)
+ [Outputs](#enable-visual-artifacts-node-output)

(Figure: enablevisualartifacts, enablevisualartifactsnode)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| VSync | Number | Amount of vsync (vertical sync) visible. |
| VSync Frequency | Number | Frequency of the vertical sync. |
| Interlacing | Number | Amount of interlacing visible. |
| Interlacing Tiling | Number | Amount of interlacing tiling. |
| Interlacing Rotation | Number | Amount of interlacing rotation. |
| Sync Wave Phase | Number | Sync wave phase. |
| Sync Wave Frequency | Number | Sync wave frequency. |
| Sync Wave Amplitude | Number | Sync wave amplitude. |
| Chroma Shift | Number | Chromatic shift. |
| Grain | Number | Amount of image grain. |
| Color Tint | Number | Amount of color tinting. |
| Texture Name | String | Visual artifacts mask texture. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Enable Water Droplets

### Enable Water Droplets

Puts a water effect on the screen that seems to come from different sources. Where the **[Enable Rain Drops](enable-rain-drops-node.md)** node falls short, this one models a splash of water tossed against the screen — handy, for instance, as the camera emerges from water.

For turning the effect off, refer to [Disable Water Droplets](disable-water-droplets-node.md).

**Contents**
+ [Inputs](#enable-water-droplets-node-input)
+ [Outputs](#enable-water-droplets-node-output)

(Figure: enablewaterdropletsnode, enablewaterdroplets)

**Example**

(Figure: Use the Enable Water Droplets node to have water wash down the screen.)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of water.Default value: `5` |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the effect starts. |

## Enable Water Flow

### Enable Water Flow

Renders water streaming down the whole screen. It fits scenarios where the player stands beneath running water, like a waterfall.

For turning the effect off, refer to [Disable Water Flow](disable-water-flow-node.md).

**Contents**
+ [Inputs](#enable-water-flow-note-input)
+ [Outputs](#enable-water-flow-node-output)

(Figure: enablewaterflow, enablewaterflownode)

**Example**

(Figure: Use the Enable Water Flow node to simulate waterfall effects on the screen .)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Amount | Number | Amount of water. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## HDR Settings

### HDR Settings

[Illuminance and Auto Exposure Key](enviro-lighting-luminance-scene-key.md) covers how the auto exposure key setting governs scene exposure and decides whether the tone-mapped image reads as bright or dark. The tone mapping of a scene is shaped by several more settings too, grouped together under the name HDR (high dynamic range) inside the **Time of Day Editor**.

The film curve parameters in the **Time of Day Editor** map onto equivalent parameters from real camera film. A film curve breaks into three regions, each with its own contrast transfer behavior:
+ The lower stretch of a film curve, tied to comparatively low exposures, is called the toe and answers to an image's low-density areas. Where an image is exposed so that regions land in the toe, almost no contrast carries through to the image.
+ The upper stretch of a film curve, tied to comparatively high exposures, is called the shoulder and answers to an image's high-density areas. Where an image is exposed so that regions land in the shoulder, almost no contrast carries through to the image.
+ The middle stretch of a film curve holds the most contrast, arising across the band of exposures that sits between the toe and the shoulder, and is called the midtones region. A relatively straight, steep slope sets this part apart from the toe and shoulder. Position your image so its important areas fall here for the greatest contrast.

**To set HDR settings parameters**

1. From Lumberyard Editor, follow **Tools**, **Other**, **Time Of Day**.

1. Pick **HDR Settings**, and under **HDR**, tune the values of the settings below.
****
[See the AWS documentation website for more details](enviro-lighting-hdr-tone-mapping.html)

1. Shut the **Time of Day** editor.

## Illuminance and Auto Exposure Key

### Illuminance and Auto Exposure Key

Illuminance — also termed luminous flux density — is the total visible light reaching a point on a surface, gathered from every direction above that surface over a given span of time. Keeping illuminance values correct lets your level's environment lighting track real-world figures closely. Beyond just producing sound light-to-dark ratios, faithful illuminance values keep tone-mapping and eye adaptation working at their best.

The table below gives real-world illuminance figures stated in luminous flux (lux). Lux, the unit of illuminance and luminous emittance, gauges lux per unit area and amounts to one lumen per square meter.

**Illuminance Values**

| Real-world illuminance | Lux Value | Uniformity Ratio | Artistic Interpretation |
| --- | --- | --- | --- |
| Full moon | 0.25 | 0.00005 | - |
| Living room | 50 | 0.01 | - |
| Clear sunrise | 400 | 0.08 | - |
| Office | 500 | 0.1 | - |
| TV studio | 1,000 | 0.2 | - |
| Overcast day | 15,000 | 3.0 | ~ 1.5 |
| Indirect sunlight (in shadow) | 20,000 | 4.0 | ~ 2.0 |
| Direct sunlight | 100,000 | 20.0 | ~ 10.0 |

How much light exposure a scene gets, and whether the tone-mapped image ends up bright or dark, is controlled by the **Auto Exposure Key** setting. Because it's derived automatically from the scene's average illuminance, sticking to standard real-world illuminance levels matters. Other settings that touch a scene's tone mapping are covered in [HDR Settings](enviro-lighting-hdr-tone-mapping.md).

Operating in exposure value (EV) units, Lumberyard's auto-exposure mode is switched on through the **r_HDREyeAdaptationMode** console variable.

To reach the illuminance you're after in an environment level, the settings below come into play. For more, see [Setting Daytime Atmospheric Effects](sky-day-atmosphere.md).
+ Sun color
+ Sun color multiplier
+ Sun intensity
+ Sun intensity multiplier

## Adding Custom Game Icons

### Adding Custom Game Icons

A custom icon can be placed in the upper-left title bar of your game's window.

**To add a custom game icon**

1. Build an icon named `default_icon`. Acceptable formats are `.tif`, `.png`, `.tga`, or `.bmp`.

1. Drop the icon file into your game's `\textures` directory.

## Building Lumberyard projects

### Building Lumberyard projects

Compiling your Amazon Lumberyard game sits at the heart of development — it's how debugging, testing, and distribution all happen. This part of the guide covers setting up your Lumberyard builds, kicking off a first build, understanding the build types on offer and their purposes, and working with the Waf build system.

For steps on bundling assets and shipping them in a release build, see [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md).

### Your First Lumberyard Build

Among the earliest things to tackle in Lumberyard is setting up the build system and watching your [configured game project](configurator-intro.md) run as either a stand-alone executable or a Visual Studio Solution.

**Note**
Building your Lumberyard game requires a copy of [Microsoft Visual Studio 2017] if, in Lumberyard Setup Assistant, you chose any of these options:
Compile the game code
Compile the engine and asset pipeline
Compile the Lumberyard Editor and tools

**Configure and build a Lumberyard game**

1. Launch a command line window and move into the `Lumberyard_version\dev` directory.

1. Set up the build system:

```
   lmbr_waf configure
   ```

1. Compile your game project in profiling mode:

```
   lmbr_waf build_win_x64_vs2017_profile -p game_and_engine
   ```

How long the build runs depends on your hardware.

For the broad steps behind a release build in Lumberyard, see [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md). Details on building releases for Android and iOS live in [Developing for Android and iOS with Lumberyard](mobile-support-intro.md).

### Topics

| Topic | Description |
| --- | --- |
| [Game Build Types in Amazon Lumberyard](game-build-types.md) | Learn about the available types of Amazon Lumberyard builds and when to use them during development. |
| [Using the Waf Build System](waf-intro.md) | Learn about the Waf build system, which is used by Lumberyard to configure and build game code. |
| [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md) | Run through a tutorial and learn how to use the Asset Bundler, along with Waf, to create release builds. |
| [Adding Custom Game Icons](game-build-custom-game-icons.md) | Add a custom icon to display in your game's window as part of a release. |

## Cloud Canvas Gem

### Cloud Canvas Gem

The Cloud Canvas Gem opens up Cloud Canvas visual scripting against AWS services. Through Cloud Canvas you can assemble connected game features drawing on Amazon DynamoDB (DynamoDB), Amazon Lambda, Amazon Simple Storage Service (Amazon S3), Amazon Cognito, Amazon Simple Notification Service (Amazon SNS), and Amazon Simple Queue Service (Amazon SQS). It also lets you craft cloud-hosted features — daily gifts, in-game messages, leaderboards, notifications, server-side combat resolution, and asynchronous multiplayer play (card games, word games, ghost racers, and the like). Cloud Canvas spares you from procuring, configuring, or running host servers yourself, and it cuts or removes the need to write server code for your connected gameplay features.

Reaching AWS services by way of Cloud Canvas can carry separate charges and added terms. For more, see [Implementing Connected Features with Cloud Canvas](cloud-canvas-intro.md).

## Cloud Canvas Cloud Gems

### Cloud Canvas Cloud Gems

A Cloud Canvas cloud gem bundles everything you need to weave AWS cloud-connected functionality into your project. Each cloud gem packages a particular slice of cloud-connected functionality, its assets, and its AWS resource definitions.

### Cloud Gems Included with Lumberyard

Lumberyard ships the cloud gems below, which you can switch on in a project through the [Lumberyard Project Configurator](configurator-intro.md) tool. Follow the links below for more.
+ [Dynamic Content](cloud-canvas-cloud-gem-dc-manager.md) – Lets Lumberyard `.pak` files holding new or updated game assets be pushed to the cloud, from which the game client later downloads them automatically.
+ [Player Account](cloud-canvas-cloud-gem-player-account.md) – Supplies a self-contained player authentication and management solution built on Amazon Cognito.
+ [Web Communicator](cloud-canvas-cloud-gem-web-communicator.md) – Pushes AWS cloud service events out to your game's connected editors or clients, which can act on that information to update themselves rather than polling AWS.

Reaching AWS services through Cloud Canvas can carry separate charges and added terms. For more, see [Pricing](cloud-canvas-overview-pricing.md).
