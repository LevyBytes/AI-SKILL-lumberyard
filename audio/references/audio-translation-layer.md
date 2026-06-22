# Audio Translation Layer, Audiokinetic Wwise, Using A Different Wwise Version, Connecting Wwise To The Editor And Game ...

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Audio Translation Layer; Audiokinetic Wwise; Using a Different Wwise Version; Connecting Wwise to the Editor and Game; Comparing Wwise Full to Wwise LTX; Setting up a Wwise Project; Upgrading Wwise LTX to the Full Version; Setting up Wwise LTX.

## Audio Translation Layer

### Audio Translation Layer

Tracking the audio system's state and relaying the game's requests down to the underlying audio middleware is the job of the Audio Translation Layer (ATL). Carrying no middleware-specific code of its own, the ATL is a generic layer, and that is precisely what makes swapping in different audio middleware implementations possible. Beyond loaded audio files such as soundbanks, the ATL also keeps charge of audio objects and the states they're in.

### Audio Controls Editor

The **Audio Controls Editor** (ACE), a plugin for Lumberyard Editor, looks after the mappings that tie game-side ATL controls to their audio middleware counterparts.

A flexible project workflow is what ATL controls buy you, as these scenarios illustrate:
+ You're set to fold sounds into your game, yet the audio middleware content doesn't exist yet. Go ahead and build the ATL controls and wire them into the game first; once the audio content is finished, connect those existing ATL controls to the new middleware controls.
+ Further into your project you revise the middleware controls, which severs their connections to the ATL controls. Rather than tracking down every spot where a sound was used, just mend the connection between the ATL and the middleware, and that repairs the broken connections on its own.

**Topics**
+ [Audio Controls Editor](#audio-architecture-ace)
+ [Using the Audio Controls Editor](audio-atl-editor.md)
+ [ATL Controls](audio-default-controls.md)

## Audiokinetic Wwise

### Audiokinetic Wwise

When it comes to Audiokinetic's Wwise audio middleware technology, Lumberyard backs two flavors:
+ **Wwise** – Advanced features, third-party plugin support, full surround capability, and more all ship in the complete product. Wwise is a separate purchase.

For information, see the Audiokinetic website.
+ **Wwise LTX** – Bundled with Lumberyard is this exclusive, free edition of Wwise. Its authoring workflow is streamlined, which makes Wwise LTX a fine on-ramp for newcomers.

For a comparison of features, see [Comparing Wwise Full to Wwise LTX](audio-wwise-ltx-full-comparison.md).

Two pieces make up the Wwise software: the SDK and the Authoring Tool. Inside the SDK are the headers and libraries that link against the Lumberyard engine code, whereas the Authoring Tool is the application you use to edit, tweak, test, and profile the sounds in your project.

**Topics**
+ [Setting up Wwise LTX](audio-wwise-using.md)
+ [Setting up a Wwise Project](audio-wwise-project-setting-up.md)
+ [Connecting Wwise to the Editor and Game](audio-wwise-connecting-editor-game.md)
+ [Comparing Wwise Full to Wwise LTX](audio-wwise-ltx-full-comparison.md)
+ [Upgrading Wwise LTX to the Full Version](audio-wwise-upgrade.md)
+ [Using a Different Wwise Version](audio-wwise-advanced-version-configuration.md)

## Using a Different Wwise Version

### Using a Different Wwise Version

The versions Lumberyard officially supports are Wwise LTX 2018.1.2.6762 and Wwise full 2018.1.4.6807.

An older or newer Wwise build is an option too. Be aware, though, that Lumberyard has dropped support for versions 2016 and earlier.

### Configuring an Earlier Version of Wwise for Lumberyard

To move to the 2017 version of Wwise, work through this procedure.

**To configure Lumberyard for the 2017 version of Wwise**

1. Browse to the `lumberyard_version\dev\Gems\AudioEngineWwise\Code` directory.

1. Using a text editor, open `wwise_backwards_compatibility.README.txt`.

1. Work through the instructions in that file. What follows is an overview of them.

1. Grab a 2017 version of Wwise.

1. From the Wwise install directory, copy the `Wwise_version\SDK` directory across into the `lumberyard_version\3rdParty\Wwise` directory.

1. Using a text editor, open `lumberyard_version\dev\SetupAssistantConfig.json` and change the Wwise version recorded in it.

This points Lumberyard Setup Assistant at that particular version instead.

1. Drop in a `.json` file declaring the Wwise 2017 SDK for WAF.

1. With those steps finished, run Lumberyard Setup Assistant along with the `lmbr_waf configure` command to scan for errors.

Assuming none turn up, build Lumberyard Editor and Engine for Wwise 2017.

### Configuring a Later Version of Wwise for Lumberyard

Audiokinetic puts out new Wwise versions often. A later one may well play nicely with the version Lumberyard currently supports without forcing major code changes. That said, minor revisions can ship API updates that demand code changes in Lumberyard, and major revisions can demand code changes plus deeper migration.

To move up to a later Wwise version, run through the procedure below.

**To configure Lumberyard for a later version of Wwise**

1. Grab whichever Wwise version you want.

1. From the Wwise install directory, copy the `Wwise_version\SDK` directory across into the `lumberyard_version\3rdParty\Wwise\your_new_wwise_version` directory.

1. Using a text editor, open `lumberyard_version\dev\SetupAssistantConfig.json` and swap every occurrence of **2018.1.4.6807** for the version you downloaded.

This points Lumberyard Setup Assistant at the version you specify.

`SetupAssistantConfig.json` holds one section for **Wwise** and a separate one for **Wwise LTX**. Edit the **Wwise** section only.

1. Save `SetupAssistantConfig.json` and close it.

1. Launch Lumberyard Setup Assistant, then confirm on the **Install optional SDKs** page that the new Wwise SDK version is set up correctly.

You'll spot that Lumberyard Setup Assistant's setup instructions still cite Wwise 2018.1.4.6807. That text can be ignored.

1. Carry out the steps to upgrade [Wwise](audio-wwise-upgrade.md).

## Connecting Wwise to the Editor and Game

### Connecting Wwise to the Editor and Game

A remote link between Wwise and Lumberyard can be set up for the debug and profile builds of your Lumberyard project. Out of the box this feature is switched off. Take note that remote connecting isn't supported for performance and release builds.

**To enable remote connection**

1. Using a text editor, create a file inside the `lumberyard_version\dev` directory and call it `user.cfg`.

1. Open that file and key in the following parameter and value: **s_WwiseEnableCommSystem=1**.

1. Save it.

1. Start up your game or Lumberyard Editor.
**Note**
Should your game or Lumberyard Editor already be running, close it and reopen it.

1. Launch the Wwise Authoring Tool and open the Wwise project tied to your game.

1. Over in the Wwise Authoring Tool, click the toolbar's **Connect to Remote Platform** icon: ![[Image NOT FOUND]]

A roster of computers you can connect to shows up in the **Remote Connections** dialog.

1. Highlight the `Localhost` entry and click **Connect**. As a check that the connection took, watch for the "Connected to" text in the Wwise toolbar.
**Note**
`Localhost` stands for whichever game or Lumberyard Editor instance is running on your own machine with remote connection switched on.

1. From here you can edit parameters live, mute or solo objects or sounds, and adjust effects right in the Wwise project. With the remote connection live, the changes are audible at once. Beyond profiling, remote connecting also lends itself to debugging.

For anything further on working with the remote connection, along with handy tips, turn to the documentation that ships with Wwise.

## Comparing Wwise Full to Wwise LTX

### Comparing Wwise Full to Wwise LTX

Feature by feature, the comparison table below boils down where Wwise LTX and Wwise Full part ways.

****

| Feature | Wwise | Wwise LTX |
| --- | --- | --- |
| Sound SFX | Yes | Yes |
| Sound Voice | Yes | Yes |
| Sound Voice | Yes | Yes |
| Actor Mixer | Yes | No |
| Virtual Folders | Yes | Yes |
| Work Units | Yes | Default Only |
| Physical Folders | Yes | No |
| Audio Bus | Yes | Yes No channel configuration |
| Motion Bus | Yes | No |
| Auxiliary Bus | Yes | Yes |
| Interactive Music | Yes | No |
| Events | Yes | Yes Some actions unavailable |
| Dialog Event | Yes | No |
| Sound Bank Management | Yes | No |
| Switches | Yes | Yes |
| States | Yes | Yes No property binding |
| Game Parameters | Yes | Yes |
| Effects Share Sets | Yes | Yes Limited list of effects |
| Attenuations Share Sets | Yes | Yes |
| Conversion Settings Share Sets | Yes | Yes |
| Modulators Share Sets | Yes | No |
| Soundcaster Sessions | Yes | Yes |
| Mixing Desk Sessions | Yes | No |
| Control Surface Sessions | Yes | No |
| Queries | Yes | No |
| Override Parent | Yes | No |
| Surround Sound | Yes | No Stereo only |
| RoomVerb Effect | Yes | Yes |
| Delay Effect | Yes | Yes |
| Parametric EQ Effect | Yes | Yes |
| All Other Effects | Yes | No |
| Audio Input Source | Yes | Yes |
| Sine Source | Yes | Yes |
| Tone Generator Source | Yes | Yes |
| Silence Source | Yes | Yes |
| Motion Generator Source | Yes | No |
| Synth One Source | Yes | No |
| External Sources | Yes | No |
| REV Plugin | Yes Available with license | Yes Available with license |
| SoundSeed Air / Impact Plugins | Yes Available with license | Yes Available with license |
| Convolution Reverb Plugin | Yes Available with license | Yes Available with license |
| User-Defined Auxiliary Send Volumes | Yes | No |
| Game-Defined Auxiliary Send Volumes | Yes | Yes |
| Bus Volume | Yes | Yes |
| Voice Volume | Yes | Yes |
| Voice Pitch | Yes | Yes |
| Voice Low-Pass Filter | Yes | Yes |
| Voice High-Pass Filter | Yes | Yes |
| All Sends Properties | Yes | No |
| Output Bus Volume/Low-Pass/High-Pass | Yes | No |
| Bus Effect | Yes | Yes Only 1 effect available No render effect |
| Conversion Settings | Yes | Yes |
| Initial Delay | Yes | Yes |
| 2D / 3D | Yes | Yes |
| Attenuation | Yes | Yes |
| Panner 2D Slider | Yes | Yes |
| RTPC | Yes | Yes Except for LFO, Envelope, or MIDI parameters |
| Perforce / SVN | Yes | Yes |
| Property Editor | Yes | Yes A subset of the tabs |
| Property Editor - General Settings | Yes | Yes Modified |
| Property Editor - Source Settings | Yes | Yes Modified |
| Property Editor - Effects | Yes | No |
| Property Editor - Positioning | Yes | No |
| Property Editor - RTPC | Yes | Yes |
| Property Editor - States | Yes | No |
| Property Editor - HDR | Yes | No |
| Property Editor - Mixer-Plugin | Yes | No |
| Property Editor - Motion | Yes | No |
| Property Editor - MIDI | Yes | No |
| Property Editor - Advanced Settings | Yes | No |
| Transport | Yes | Yes |
| Soundcaster | Yes | Yes |
| Contents Editor | Yes | Yes |
| Contents Editor | Yes | Yes |
| List View | Yes | Yes |
| Query Editor | Yes | No |
| Reference View | Yes | No |
| Multi-Editor | Yes | No |
| Project Explorer | Yes | Yes With limitations |
| Conversion Settings | Yes | Yes |
| Effect Editor / Source Editor | Yes | Yes |
| Modulation Editor | Yes | No |
| Event Editor | Yes | Yes |
| Event Viewer | Yes | Yes |
| Remote Connection | Yes | Yes |
| Capture Log | Yes | Yes |
| Advanced Profiler | Yes | No |
| Game Object 3D View | Yes | No |
| Game Object Explorer | Yes | No |
| Performance Monitor | Yes | Yes |
| Voice Monitor | Yes | No |
| Profiler Statistics | Yes | No |
| Schematic View | Yes | No |
| Attenuation Editor | Yes | Yes |
| Position Editor | Yes | No |
| Control Surfaces | Yes | No |
| Integrity Report | Yes | No |
| Loudness Meter | Yes | No |
| Meter | Yes | Yes |
| MIDI Keymap Editor | Yes | No |
| Mixing Desk | Yes | No |
| Music Views | Yes | No |
| SoundBank Views | Yes | No |

## Setting up a Wwise Project

### Setting up a Wwise Project

When hunting for Wwise project files, the **Audio Controls Editor** checks the `lumberyard_version\dev\game_project\Sounds\wwise_project\` directory.

For the Wwise Soundbanks, Lumberyard's search lands on the `lumberyard_version\dev\game_project\Sounds\wwise\` directory.

### Creating a Wwise Project

**To create a Wwise project**

1. Out of the Start menu, launch **Wwise Launcher**.

1. On the **WWISE** tab, choose **Launch Wwise (64-bit)**.
**Note**
With several Wwise versions installed, open the one you installed for Lumberyard.

1. Within the **Project Launcher** dialog, click **New**.

1. In the **New Project** dialog, type a **Name** for the project.
**Note**
From your project's name, Wwise spins up a directory of the same name. You'll rename that directory `wwise_project` later, though.

1. For the **Location**, point to the `lumberyard_version\dev\game_project\Sounds` directory; create it if it isn't there.

1. Look over the rest of the options, adjust as needed, then click **OK**.

1. On the full version of Wwise, the **License Manager** dialog turns up. If you hold a license key, paste or import it and click **Save**.

Lacking a license key, click **Close**.

1. Quit Wwise.

1. Using a file explorer, head to the `lumberyard_version\dev\game_project\Sounds` directory.

1. Rename the project directory you made back in step 4 to **wwise_project**.

1. Beside `wwise_project`, add another directory named **wwise** if one isn't there yet. Your Wwise soundbanks will be generated into it.

1. Reopen Wwise.

1. Choose **Open Other**.

1. Browse to the `lumberyard_version\dev\game_project\Sounds\wwise_project` directory.

1.  Pick the `.wproj` file and click **Open**.

### Generating New Soundbanks

**To generate new soundbanks**

1. Open the Wwise project if it isn't open already.

1. Go to **Project**, **Project Settings**.

1. On the **SoundBanks** tab, within the **SoundBank Paths** section, edit the **SoundBank Folder**, choose the `wwise` directory you made back in [Creating a Wwise Project](#audio-wwise-creating-new-project), then click **OK**.

1. On Wwise LTX, click **Generate Soundbank**.

On the Wwise full version:

1. Hit **F7** to bring up the **SoundBank Manager Layout**.

1. With no soundbanks present, you'll need to make one.

For a soundbank, select all of **SoundBanks**, **Platforms**, and **Languages**.

1. Click **Generate**.

1. Confirm the soundbank generation worked. To check, browse to the `lumberyard_version\dev\game_project\Sounds\wwise` directory and make sure an `Init.bnk` file plus other `.bnk` or `.wem` files are present.

For details on mapping soundbanks to ATL preloads so Lumberyard can load them, see [Using the Audio Controls Editor](audio-atl-editor.md).

### Creating Wwise Events for the Default ATL Controls

**To create Wwise events for the default ATL controls**

1. Open the Wwise project if it isn't open already.

1. Click the **Events** tab.

1. Beneath the **Default Work Unit**, pick or make a directory to hold default ATL controls.

1. Right-click that directory to bring up the context menu, then choose **New Child**, **Empty Event**.

1. Make five empty events with these names:
   + **do_nothing**
   + **get_focus**
   + **lose_focus**
   + **mute_all**
   + **unmute_all**
**Note**
The **get_focus** and **unmute_all** events unmute the Master Audio Bus.
The **lose_focus** and **mute_all** events mute the Master Audio Bus.

1. Save the project.

1. [Generate soundbanks](#audio-wwise-generating-new-soundbanks).

1. Within Lumberyard Editor, open the **Audio Controls Editor**.

1. Map these Wwise events onto the default ATL controls.

1. Choose **File**, **Save All**.

## Upgrading Wwise LTX to the Full Version

### Upgrading Wwise LTX to the Full Version

Moving from Wwise LTX up to the full version of Wwise is a matter of working through the procedures collected in this topic.

**Topics**
+ [Upgrading the SDK](#audio-wwise-upgrading-sdk)
+ [Upgrading Your Project](#audio-wwise-upgrading-project)
+ [Upgrading Your Soundbanks](#audio-wwise-upgrading-soundbanks)

With the SDK, project, and soundbanks all upgraded, you're free to open your game in Lumberyard and test your sounds.

### Upgrading the SDK

**To upgrade the SDK**

1. Open **Wwise Launcher**. Don't have it yet? Grab it from .

1. On the **WWISE** tab, under **Install New Version**, drop the menu open and choose **Wwise 2018.1.4.6807**, the version Lumberyard supports.

1. Click **Install**.

1. Under **Packages**, choose **SDK (C++)**.

1. Under **Deployment Platforms**, choose whichever platforms your project requires.

A few platform components only become available once you buy them from Audiokinetic. For more on licensing, see .

1. Type in the installation directory and click **Next**.

1. Choose the plugins to install, then click **Install**.

1. Once installation wraps up, browse to the `lumberyard_version\3rdParty\Wwise` directory.

1. Make a directory called **`2018.1.4.6807`**.

1. Head to the Wwise installation directory you named back in step 6, and copy its `SDK` directory into the `lumberyard_version\3rdParty\Wwise\2018.1.4.6807` directory.

1. To confirm that Lumberyard sees the Wwise installation and configuration:

1. Launch Lumberyard Setup Assistant.

1. On the **Install optional SDKs** page, check for a green checkmark beside **Audiokinetic Wwise**.

1. Browse to the `lumberyard_version\dev\Gems\AudioEngineWwise\Code` directory.

1. Using a text editor, open the `wscript` file.

1. Change the `wwise_flavor` parameter from `WWISELTX` to **WWISE**, then save the file.

This tells the WAF build system to use Wwise rather than Wwise LTX.

1. Configure WAF and build the project. For more information, see [Building Lumberyard projects](game-build-intro.md).

### Upgrading Your Project

With Lumberyard configured and built successfully, you can move on to upgrading your project's content. The assumption here is that a Wwise LTX project is already set up for your game project.

Use this procedure to bring an existing Wwise LTX project up to the full version of Wwise.

**Prerequisites**
Should your Wwise LTX project and soundbanks sit under source control, check them out first. Check out the whole `lumberyard_version\dev\game_project\Sounds` directory. Once the upgrade is done, pick out the files that were created, then revert any that went unmodified before you submit them.

**Important**
While the upgrade runs, read every message Wwise puts up.

**To upgrade your project**

1. Open **Wwise Launcher**.

1. On the **WWISE** tab, in the **Versions Installed** list, locate **2018.1.4.6807**. Make sure the full revision is shown.

1. Click **Launch Wwise (64-bit)**.

1. The first time you run the Wwise Authoring Tool for this version, an End-User License Agreement (EULA) dialog appears. Read it over and accept the EULA.

1. In the **Project Launcher** dialog, click **Open Other** and open your game project's `file_name.wproj` file.

That file lives in the `lumberyard_version\dev\game_project\Sounds\wwise_project` directory.
   + Should a message say you're upgrading from an earlier Wwise version, the Wwise project XML schema needs upgrading. The message names which files will be updated and flags any that are read-only.
   + That message also notes this is a one-way project upgrade. Put differently, the upgraded project will no longer open in Wwise LTX. Back up your Wwise LTX project before you click **Yes** on this message.
   + Every change made gets listed in the **Project Load Log** message. It may report default work units that were missing and got created during the upgrade.
   + Should your Wwise project be under source control, be sure to add these `.wwu` files to your depot.

1. Close the message and save the Wwise project.

A single generic platform is all Wwise LTX uses. Once upgraded to Wwise, you can edit the platforms for your project.

### Upgrading Your Soundbanks

With the SDK and your project upgraded, you can go ahead and rebuild your soundbanks.

**Note**
Wwise LTX runs on a single **Generic** platform. Edit the platforms by way of **Project**, **Platform Manager**. Change the platforms and you'll have to reopen your project.

**To upgrade your soundbanks**

1. Open your project in Wwise.

1. Click **Project**, **License Manager**.

1. Opt to either import your license or paste it in from the clipboard.

1. Click **Save**.

1. Go to **Project**. Click **Project Settings** or press **Shift+K**, then pick the **SoundBanks** tab.

1. For every platform in your project, click the ellipsis to bring up the **Post-Generation Step** editor.

1. Inside the **Post-Generation Step** editor, click **Load**, **From Last Location**.

1. Browse to the `lumberyard_version\dev\Tools\WwiseAuthoringScripts` directory, pick the `ly_copy_output_and_generate_metadata.wcmdline` file, and click **Open**.

1. Click **OK** in the **Post-Generation Step** editor.

1. Click **OK** in the **Project Settings** window.

1. Bring up the **SoundBank Layout**. Press **F7** or click **Layouts**, **Soundbank**.

1. Select all of **SoundBanks**, **Platforms**, and **Languages**.

1. Click **Generate**. Progress shows in the **Generating SoundBanks** dialog.

When generation fails, the usual culprits are read-only files or a project with no license applied.

Lumberyard is now on the full version of Wwise. Go ahead and start Lumberyard Editor and your game to test your sounds.

## Setting up Wwise LTX

### Setting up Wwise LTX

Bundled into Lumberyard is Audiokinetic Wwise LTX, an exclusive, free edition of the Audiokinetic Wwise audio middleware. Wwise LTX lets sound designers and composers craft rich soundscapes for your games while working separately from the engineering team.

Does your game call for advanced features? You can step up to the full version of Wwise. For more information, see [Upgrading Wwise LTX to the Full Version](audio-wwise-upgrade.md).

**Topics**
+ [Installing Wwise LTX Authoring Tool](#audio-installing-wwise)
+ [Running the Wwise LTX Authoring Tool](#audio-setting-wwise-authoring-tool)
+ [Accessing Wwise LTX Documentation](#audio-wwise-using-documentation)

### Installing Wwise LTX Authoring Tool

Authoring sounds for your game with Wwise LTX starts with installing the Wwise LTX Authoring Tool.

**To install Audiokinetic Wwise LTX Authoring Tool**

1. Run [Lumberyard Setup Assistant](lumberyard-launcher-using.md).

1. Choose **Install software**.

1. Find the **Audiokinetic Wwise LTX Authoring Tool** entry under Optional software and choose **Install it**, which kicks off the Wwise Launcher.

1. If you're asked to sign in to your Audiokinetic account, supply the requested details and choose **Log in**, or choose **Sign up now** to make an account.

1. Pick the installation components and settings you want for Wwise LTX, or take the default, and then choose **Next**.
**Note**
Lumberyard's `3rdParty` directory already carries the Wwise LTX SDK. For a leaner install, you can clear the SDK component along with every deployment platform.

1. Look over the installation Target Directory, update it if needed, then choose **Install**.

1. Read the license terms, then choose **Accept** if you want to go ahead with installation.

1. Once the install finishes successfully, close the **Wwise Launcher** and head back to Lumberyard Setup Assistant. It should now report Wwise LTX as installed, and you can close Lumberyard Setup Assistant.
**Note**
There's no need to install the newer Wwise version the Wwise Launcher lists; Lumberyard doesn't require it.

### Running the Wwise LTX Authoring Tool

Running the Wwise LTX Authoring Tool means first opening or creating a project. A Wwise LTX audio project you can start from ships with both the Samples Project and Starter Game.

**To run the Wwise LTX Authoring Tool from Wwise Launcher**

1. Run **Wwise Launcher**.

1. Pick the **Wwise** tab, find the LTX installation, and choose **Launch Wwise (64-bit)**. If you'd rather, choose the wrench icon to open a menu and choose **Create Desktop Shortcut**, which speeds up launching the authoring tool next time.

1. On your first run of Wwise LTX, you're prompted once more to review and accept the End-User License Agreement (EULA). Having accepted the EULA, choose **Open Other** in the **Project Launcher** dialog box. As you keep using the Wwise Launcher, you'll be able to pick from recently opened Wwise projects and choose **Open Selection**.

1. Browse to one of the directories below, pick the `.wproj` file you find there, and choose **Open**:
   + `lumberyard_version\dev\SamplesProject\Sounds\wwise_project`
   + `lumberyard_version\dev\StarterGame\Sounds\wwise_project`

1. Or, if you're not using the Samples Project or the Starter Game project, you can choose **New** in the **Project Launcher** dialog box to make a Wwise LTX project.

For more on setting up Wwise for your game project, see [Setting up a Wwise Project](audio-wwise-project-setting-up.md).

### Accessing Wwise LTX Documentation

You can reach the Wwise LTX documentation from inside the Wwise Authoring Tool.

**To access Wwise LTX documentation**

1. Run the **Wwise LTX Authoring Tool**.

1. From the **Help** menu, choose **Wwise Help**.
