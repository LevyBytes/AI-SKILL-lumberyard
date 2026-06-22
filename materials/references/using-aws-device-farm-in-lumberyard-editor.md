# Using Aws Device Farm In Lumberyard Editor, Lumberyard Performance Tuning Guidelines For Mobile Devices

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using AWS Device Farm in Lumberyard Editor; Lumberyard Performance Tuning Guidelines for Mobile Devices.

## Using AWS Device Farm in Lumberyard Editor

### Using AWS Device Farm in Lumberyard Editor

With [AWS Device Farm ] you can run your Android or iOS apps across a wide range of device types without owning any of the hardware. It helps surface and fix compatibility problems across many devices at once. The [Device Farm Developer Guide] covers Device Farm in more depth.

As of Lumberyard 1.20, the Lumberyard Editor [Deployment Tool](android-build-deploy.md) lets you set Device Farm as one of your deployment targets.

![[Lumberyardintegration with AWS Device Farm.]]

### Prerequisites

Before using Device Farm from Lumberyard Editor, make sure you meet these requirements:
+ The Cloud Gem Framework gem, enabled for your project in the Project Configurator.
![[The Cloud Gem Framework gem in Project Configurator.]]

To learn how the Project Configurator enables gems, consult [Enabling Gems](gems-system-using-project-configurator.md).
+ A set of Amazon Web Services (AWS) credentials and access keys.
  + Lacking an AWS account, walk through the steps below to set one up.

**To sign up for an AWS account**

1. Open the AWS account sign-up page.

1. Follow the online instructions.

A portion of registration asks you to take a phone call and key a verification code into the phone's keypad.
  + Details on access keys live at [How do I create an AWS access key?].
  + The [AWS Free Tier] page explains the AWS Free Tier.
+ Device Farm expects a shader compiler to be running on an Amazon Elastic Compute Cloud (Amazon EC2) instance. See [Running the Shader Compiler on Amazon EC2](ios-android-running-shader-compiler-amazon-EC2.md) for the details.

### Creating an AWS Profile in Lumberyard Editor

Once you hold a set of AWS credentials, turn them into a Lumberyard Editor profile.

**To enter your credentials in Lumberyard Editor**

1. From Lumberyard Editor, choose **AWS**, **Credentials manager**.
![[Open Credentials manager]]

1. Within the **Credentials Manager** dialog box, click **Add profile**.
![[Click Add profile]]

1. In the **Add profile** dialog box, fill in the requested fields.
![[Enter profile information for your AWS account in Lumberyard Editor]]
   + For **Profile name**, type a name for the profile.
   + For **AWS access key** and **AWS secret key**, type the access key and secret key.

**Important**

Keep these credentials private and never commit them to source control. They give control of your AWS account, and a bad actor could rack up charges.

1. Click **Save**.

1. In **Credentials Manager**, click **OK**.

A profile tied to your credentials now exists. It is stored locally on your machine inside your AWS credentials file, which typically sits in your C:\Users\`user_name`\.aws\ directory.

### Accessing the Device Farm Console from Lumberyard Editor

With the new profile chosen in the **Credentials Manager**, Lumberyard Editor can open the Device Farm console for you.

**To access the Device Farm console from Lumberyard Editor**

1. Choose **AWS**, **Credentials Manager** and confirm a profile is selected.

1. Choose **AWS**, **Open AWS Console**, **Device Farm**. Doing so logs you into AWS and starts a fresh session.

### Configuring a Deployment for AWS Device Farm

With a valid AWS profile picked in Lumberyard Editor, the [Deployment Tool] lets you set up a deployment aimed at AWS Device Farm.

**To configure a deployment for AWS Device Farm.**

1. Confirm a valid AWS profile is selected.

1. From Lumberyard Editor, choose **File**, **Project Settings**, **Deploy to device**.

1. In **Deployment Tool**, under **Deploy**, click the **AWS Device Farm** tab.
![[AWS Device Farm features in the Deployment Tool.]]

1. The options listed below pertain specifically to Device Farm.
****
[[See the AWS documentation website for more details]]

1. Adding a device pool brings up the **Device Farm Device Pool** dialog box, which pulls the current list of supported devices from Device Farm.
![[Configuring a Device Farm device pool.]]

1. For **Name**, type a name for your device pool, then pick the devices you want your application tested against.

1. Click **Save**.

### Building and Deploying an App to AWS Device Farm

You are now set to build your app and push it to Device Farm.

**To build and deploy an app to AWS Device Farm**

1. Click **Deploy to Device Farm**. The deployment moves through these stages:

1. Process all assets. The first time assets are processed for the target platform, this can run for a while.

1. Run the WAF build command using `--deploy-android=False` `--android-asset-mode=apk_files`.

1. Run the WAF package command using *--deploy-android=False --android-asset-mode=apk_files*.

1. Upload the app that is created to Device Farm.

1. Schedule the test run on Device Farm.

1. With a test run scheduled, watch its progress in the Deployment Tool's **Device Farm Log** section. Device Farm data updates every 10 seconds.
![[Using the Device Farm Log in the Deployment Tool.]]
**Note**
On some devices the Device Farm test fails when the device is too slow to respond to input. Should that happen, add `r_ShadersAsyncCompiling=1` to your `system_android_es3.cfg` file so shader loads block the main UI thread and it keeps responding.

1. Right-click a run and choose **View details in AWS console** to open that test run in the Device Farm console.

1. Right-click a run and choose **Delete** to remove a test run.

## Lumberyard Performance Tuning Guidelines for Mobile Devices

### Lumberyard Performance Tuning Guidelines for Mobile Devices

The guidelines that follow cover producing art assets for mobile games in Lumberyard and dialing in Lumberyard performance on mobile hardware.

**Topics**
+ [Art Guidelines](#ios-android-performance-art-guidelines)
+ [Engineering Guidelines](#ios-android-performance-engineering-guidelines)
+ [GPU Memory (GMEM)](#ios-android-performance-using-gpu-memory-gmem)
+ [Memory and App Size](#ios-android-performance-memory-app-size-guidelines)
+ [Particle Rendering Features and Performance](#ios-android-performance-particle-rendering-guidelines)

### Art Guidelines

What follows are guidelines covering geometry, lighting, cascade shadow maps, and materials.

### Geometry Guidelines

Keep these points in mind as you author geometry for a mobile game:
+ Fewer separate objects cuts draw calls dramatically. On mobile hardware, aim for 750 draw calls or fewer.
+ Lean on instances where it makes sense. Build a slice in Lumberyard Editor, then drop multiple instances of that slice into the level.
+ Build in geometry level of detail ([LOD]). Halve the geometry at each LOD step.
  + Group the high resolution LOD model under `_lod0_objectname`.
  + Group the next LOD model under `_lod1_objectname_group`.
  + Name the shadow proxy model as `shadowproxy`.
  + Export the shadow proxy model with the shadow proxy material.
  + Group the shadow proxy model under the last LOD group.
**Example**

Here is an LOD setup shown in Maya.
![[Example level of detail (LOD) setup in Maya.]]
  + Tune the LOD by doing the following:

1. From Lumberyard Editor, select a level entity that carries a **[Mesh](component-static-mesh.md)** component.

1. In the **Entity Inspector**, within the **Mesh** component, under **Options**, drag the **LOD distance ratio** slider. That slider controls the distance at which the LOD pops in.

1. Tune each asset so the high resolution version only appears when it is actually needed.
+ Cap your poly count per in-game camera view like so:
  + On low-end devices, stay at 300k or under.
  + On higher-end devices, stay at 700k or under when the CPU is the bottleneck.
**Note**
To read the poly count, set **r_DisplayInfo** to **1** in the Lumberyard Editor console. The debug readout in the screen's top-right corner then reports the per-frame poly number for the scene.
+ Within the **Console** pane in Lumberyard Editor, set the `r_stats` console variable to **1** to report how many draw calls and polygons the active camera is rendering.

### Lighting Guidelines

Keep these points in mind as you light a mobile game:
+ Think hard about how many shadow-casting lights your scene contains.
+ Tune the lights by doing the following:

1. From Lumberyard Editor, select a level entity that carries a **Mesh** component.

1. In the **Entity Inspector**, within the **Mesh** component, under **Options**, change the **View distance multiplier** value. A smaller value fades the light and halts drawing earlier. This setting matters a lot for performance.
+ Only add area and projector lights when you truly need them. The lighting pass is costly.
+ Shrink the light area wherever you can. Be sparing.
+ Avoid overlapping light areas.
+ Avoid overlapping environment probe areas.
+ Steer clear of blanketing large areas with environment probes, since doing so can create edge artifacts. A 1,000 x 1,000 region, for instance, is too big for one environment probe. Split a region that large into four smaller pieces instead.
+ Fake bounced light using lights that cast no shadows. Mobile devices can't run global illumination.
**Example**

In the following scene, non-shadow casting lights stand in for global illumination (GI) bounce.
![[Example scene that uses non-shadow casting lights to simulate global illumination (GI) bounce.]]

### Cascade Shadow Map Guidelines

Console variables in Lumberyard control how cascade shadow maps are generated and how the shadow pass is optimized. These variables can apply engine-wide or be scoped to a single level. Edit the `level.cfg` file to scope the variables to one level. For details, see [Using the Console Window](console-intro.md).
+ `e_ShadowsCascadesDebug` – Turns on the cascade shadow map debug view. Each world cascade draws in a distinct color, giving you visual feedback on the area a given cascade shadow map covers.

**Example**
Below, a global shadow map (GSM) has the `e_ShadowsCascadesDebug` console variable set to **1**.

![[Example of a global shadow map (GSM) with the e_ShadowsCascadesDebug console variable set to 1.]]

The console variables below set the size of the shadow cascades and how they are generated:
+ `e_GsmLodsNum` – Sets how many shadow cascades are used. Defaults to `5`.
+ `e_GsmRange` – Sets the size, in square world units, of the first shadow cascade. The default of `3` spans three square world units. In the earlier example, that first cascade is drawn red.
+ `e_GsmRangeStep` – Sets the multiplier used to derive the size of each following shadow cascade. Defaults to `3`.

So if `e_GsmRange` is **3**, the first shadow cascade spans three square world units. Lumberyard sizes the next cascade by multiplying the first cascade by the `e_GsmRangeStep` value. With `e_GsmRangeStep` at its default of `3`, the next cascade spans nine square world units. The one after that spans 27 square world units, continuing in the same pattern.

As you tune these console variables, weigh shrinking the size and count of cascade shadow maps against preserving your game's visual quality. Setting `e_shadows` to **0** disables shadows entirely, which can be a necessity on low-end hardware.

The images below show how the global shadow map (GSM) console variables shift the cascade size and the distance they cover.

****

|
|
| **Example images for GSM impact on shadow cascade size and coverage distance** |
| --- |
| Set the e_GsmRange console variable to 1 to reduce the size of the shadow cascade. Set the e_GsmRangeStep console variable to 1.5 to reduce the area that each consecutive cascade covers. Set the e_GsmNodLods console variable to 3 to reduce the number of shadow cascades that Lumberyard uses. |
| ![[Set the e_GsmRange console variable to 1 to reduce the size of the shadow cascade.]] ![[Set the e_GsmRangeStep console variable to 1.5 to reduce the area that each consecutive cascade covers.]] ![[Set the e_GsmNodLods console variable to 3 to reduce the number of shadow cascades that Lumberyard uses.]] |

### Material Guidelines

Keep these points in mind as you build materials for a mobile game:
+ Cutting the number of separate objects and materials sharply lowers draw calls.
+ Reach for texture atlases to trim how many materials or submaterials you need, drop draw calls, and lift performance.
+ Bring texture size down to 1024 x 1024 or smaller.

### Engineering Guidelines

To let you switch features on or off according to a mobile device's performance profile, Lumberyard supplies four tiers of configuration files. They live in the `lumberyard_version/dev/Engine/Config/spec` directory:
+ `ios_low.cfg`
+ `ios_medium.cfg`
+ `ios_high.cfg`
+ `ios_veryhigh.cfg`
+ `android_low.cfg`
+ `android_medium.cfg`
+ `android_high.cfg`
+ `android_veryhigh.cfg`

Every one of these files holds a group of console variables you can use to switch engine features on or off.

Alternatively, the **Graphics Settings** window in Lumberyard Editor lets you edit these configuration files.

**To edit configuration files in Lumberyard Editor**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Settings**.

1. In the **Graphics Settings** window, do the following:

1. For **Platform**, pick your device, for example **iOS**.

1. For the configuration file you want, set the values of the various console variables. Picking **iOS**, say, surfaces the console variables and values for each configuration file (`ios_low.cfg`, `ios_medium.cfg`, `ios_high.cfg`, and `ios_veryhigh.cfg`).

As you change a configuration file's console variables, the renderer previews onscreen how the level might appear on a mobile device.
![[Example of the Graphics Settings window in Lumberyard Editor.]]

### Using android_models.xml and ios_models.xml Files

To decide which mobile devices map to the low, medium, high, or very high configuration files, Lumberyard reads two `.xml` files. The `android_models.xml` and `ios_models.xml` files sit in the `/lumberyard_version/dev/Engine/Config/gpu` directory.

**Example android_models.xml file**
The Samsung Galaxy S5 entry shows that Lumberyard accepts regular expressions in a device model number. When a device model appears more than once, the last occurrence wins and binds to its configuration file.

```
<DeviceList>
    <Config file="android_low.cfg">
        <Device model="KFTHWI"/> 
        <Device model="Nexus 7"/> 
        <Device model="Nexus 5"/> 
        <Device model="SM-N910H"/> 
        <Device model=“SM-G900\w{1,2}“/> 
   </Config>
    <Config file="android_medium.cfg">
        <Device model="SM-T217S"/> 
        <Device model="SM-N920C"/> 
    </Config>
    <Config file="android_high.cfg">
        <Device model="Nexus 6"/> 
        <Device model="Pixel"/> 
    </Config>
    <Config file="android_veryhigh.cfg">
    </Config>
</DeviceList>
```

### GPU Memory (GMEM)

GPU memory (GMEM) is a family of optimizations that taps the GPU's local memory to cut down on shuttling large textures across the CPU/GPU boundary. Which GMEM mode is available depends on the mobile device's capabilities:
+ 256 bit mode – While running the early Z pass, building the GBuffer, and deferring decals, rain, and snow passes, the engine can hold three GBuffer render targets plus depth or stencil in the GPU's local pixel memory. During the renderer's deferred shading passes, this mode likewise keeps the diffuse and specular light accumulation textures in that local GPU pixel memory.
+ 128 bit mode – During the renderer's deferred shading passes, this mode keeps the diffuse and specular light accumulation textures in the GPU's local pixel memory. It delivers a smaller performance gain than 256 bit mode. On the upside, 128 bit mode unlocks certain rendering features that 256 bit mode cannot use.
+ Disabled – In this state GMEM is either unsupported or has been switched off in the configuration files.

To detect which GMEM mode an Android device supports, the renderer checks two OpenGL extensions:
+ Framebuffer fetch (256 bit mode)
+ Pixel Local Storage (128 bit mode)

On the iOS devices Lumberyard supports, both GMEM 256 bit mode and 128 bit mode work.

### Setting the GMEM Mode

The `r_EnableGMEMPath` console variable turns GMEM on or off.
+ **0** = Switches GMEM off in the renderer.
+ **1** = Lets the renderer run GMEM in 256 bit mode. When the device lacks 256 bit support, the renderer falls back to 128 bit mode. When it lacks 128 bit support too, the renderer turns GMEM off.
+ **2** = Lets the renderer run GMEM in 128 bit mode.

GMEM can only be switched on or off as the engine starts up. Add the `r_EnableGMEMPath` console variable to one of these files:
+ `android_low.cfg`
+ `android_medium.cfg`
+ `android_high.cfg`
+ `android_veryhigh.cfg`
+ `ios_low.cfg`
+ `ios_medium.cfg`
+ `ios_high.cfg`
+ `ios_veryhigh.cfg`
+ `system_android_es3.cfg`
+ `system_ios_ios.cfg`

**Note**
To avoid visual artifacts and performance problems, never alter the `r_EnableGMEMPath` console variable while the game is running.

### Rendering Features and GMEM

GMEM lets you tune both the mode and the rendering features to hit the right visual quality and performance across a spread of mobile devices. Beefier devices might run GMEM 128 bit mode and still clear your performance targets. Use your device's configuration files together with the `android_models.xml` or `ios_models.xml` files to define your requirements.

Turning on GMEM 256 bit mode rules out these features:
+ Motion blur
+ Temporal antialiasing
+ Screen space reflections
+ Screen space directional occlusion
+ Fur
+ Deferred subsurface scattering
+ Volumetric fog
+ Deferred rain or snow occlusion

Turning on GMEM 128 bit mode rules out these features:
+ Fur
+ Deferred subsurface scattering
+ Volumetric fog
+ Deferred rain or snow occlusion

When you want a rendering feature that GMEM 128 bit mode supports but 256 bit mode does not, the renderer drops the mode to 128 automatically — even when the configuration files request 256.

Disable GMEM to make every rendering feature available.

### Memory and App Size

Since memory is scarce on mobile hardware, take steps to shrink both your app's footprint and its memory demands. Follow these guidelines:
+ Ship only the resources your game actually uses.
  + Turn on just the gems your game needs. That keeps stray code and assets out of your app bundle.
+ Ship only the assets your game actually uses.
  + Inspect your game project's `Cache` directory to see which assets the build will pack into the app bundle.
  + On Windows, run WinDirStat to spot the heaviest assets and decide whether to bundle them or host them online as a separate download.
  + Strip out editor-only assets that Asset Processor places in the `Cache` directory. That shrinks the final app bundle.
  + Strip out assets from the engine directory. Even assets your game never touches can bloat the final bundle considerably. The `defaulttextures.xml` file lists textures some game projects won't use; you'll find it in the `/lumberyard_version/dev/Engine/EngineAssets` directory.
+ Steer clear of static allocations. Doing so trims your executable's size and makes runtime memory management safer.
+ Offer downloads for region-specific assets. When your app carries localized content and you intend to ship to several regions, think about splitting the app up and hosting each region's data on Amazon S3. The dynamic content system can then fetch region-specific assets.

**Android**
To cut down a bulky app, reach for the tools bundled with the Android NDK to inspect your executable — objdump or nm, for example. The nm tool can disassemble your binaries and report the size of each code segment. It can also enumerate symbols and reveal whether code got linked into your binary unexpectedly.

### Particle Rendering Features and Performance

Particles look to sun and light volumes to figure out how the scene lights them. Since light volumes are pricey on mobile, we advise against using the feature on medium- and low-end devices. Control how particles are lit through the `e_LightVolumes` console variable, using these values:
+ `0` = Neither the sun nor light volume lights affect particles.
+ `1` = Both the sun and light volume lights affect particles.
+ `2` = Only the sun light affects particles.
