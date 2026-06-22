# In App Purchases Sample, Multiplayer Sample, Adding Variable References In Script Canvas Nodes, Programmer Guide ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: In\-App Purchases Sample; Multiplayer Sample; Adding Variable References in Script Canvas Nodes; Programmer Guide; Script Canvas Basic Sample; Commenting Nodes; Adding Bookmarks for Script Canvas.

## In\-App Purchases Sample

### In-App Purchases Sample

How to put the In-App Purchases (IAP) Gem to work in a Lumberyard application running on a mobile device is what the In-App Purchases sample shows you. For the gem itself, see [In-App Purchases Gem](gems-system-gem-inapp-purchases.md).

**Topics**
+ [Prerequisites](#sample-project-inapp-purchases-prerequisites)
+ [Testing the In-App Purchases Sample on Android](#sample-project-inapp-purchases-android-testing)
+ [Testing the In-App Purchases Sample on iOS](#sample-project-inapp-purchases-ios-testing)

### Prerequisites

Before you can use the In-App Purchases sample, you'll need each of the following:
+ Familiarity with building a Lumberyard application and pushing it to a mobile device. See [Developing for Android and iOS with Lumberyard](mobile-support-intro.md) for more.
+ An iTunes Connect account so you can set the sample up correctly for an iOS device.
+ A Google Play Developer Console account so you can set the sample up correctly for an Android device.

Loading the In-App Purchases sample means editing the `autoexec.cfg` file (found in the `\dev\SamplesProject` directory) so that it carries this line: `map Gems_InAppPurchases_Sample`

You also have to bring the product IDs in the `product_ids.json` file in line with the product IDs over in iTunes Connect or the Google Play Developer Console. That file sits in the `\dev\SamplesProject\IAP_ProductIds` directory.

### Testing the In-App Purchases Sample on Android

An Android device lets you try out the In-App Purchase samples.

**To test the In-App Purchases sample on an Android device**

1. From a command line window, build the SamplesProject application.

1. Head to the [Google Play Developer Console].

1. From the left pane, click **All Applications**.

1. Over in the right pane, click **Create Application**.

1. Walk through the steps to set up a new application. Its package name has to line up with the package name listed under `android_settings` in the `project.json` file, which you'll find in the `\dev\SamplesProject` directory.

1. After the application is created, it shows up on the **All Applications** tab in the Google Play Developer Console. Click it, then in the left pane go to **In-app Products**.

1. From the **In-app Products** page, click **Add new product** to register products buyable through the application.

1. In the left pane of the application page, click **APK** to upload the APK you compiled back in step 1.

1. Set up a closed beta test and register test accounts for it.

1. Push the application onto your device. The in-app products you set up in the Google Play Developer Console show up once you pick **Available Products** inside the application.

At this point you can buy products, view what you've purchased, and consume purchased products within the application.

### Testing the In-App Purchases Sample on iOS

An iOS device lets you try out the In-App Purchases sample.

**To test the In-App Purchases sample on an iOS device**

1. Head to [iTunes Connect].

Creating applications requires an admin account.

1. Click **My Apps**.

1. Near the top left of the page, click **+** to start a new application.

The bundle identifier has to match the one set for your product in Xcode. To track it down, open your Lumberyard project (SamplesProject, say) in Xcode. The bundle identifier also lives in the `Info.plist` file (found in the `\Code\SamplesProject\Resources\IOSLauncher` directory).

1. From the **My Apps** page, click the application you just created.

1. In the top pane of the application page, click **Features**.

1. Within the left pane of the **Features** page, click **In-App Purchases**.

1. On the **In-App Purchases** page, click **+** to register products buyable through the application.

1. Once you've finished adding in-app purchase products, return to the iTunes Connect home page.

1. In iTunes Connect, click **Users and Roles**.

1. From the **Users and Roles** page, click **Sandbox Testers**.

1. On the **Sandbox Testers** page, click **+** to register sandbox tester accounts.
**Important**
Never sign in with this account on your device. Doing so deactivates the sandbox testing account, forcing you to make a new one.

1. On your device, go to **Settings**, **iTunes**, and sign out of every account currently logged in.

1. Deploy and launch the application out of Xcode. At the prompt, sign in on the device with your sandbox tester account.

From here you can review available products, buy products, view what you've purchased, and more. Buying a product brings up a note letting you know you're in the sandbox environment and won't actually be charged.

## Multiplayer Sample

### Multiplayer Sample

How to assemble and lay out multiplayer games built on the assorted features of the [GridMate networking](network-intro.md) library is what the Multiplayer sample teaches. This new preview tries to fold in as many GridMate features as it can without claiming to be exhaustive; think of it instead as an evolving snapshot of where the networking library stands right now. Because of that, features may come and go over the sample's life — added to broaden what it does, or dropped to keep things tight.

### Building and Running the Sample

Work through the steps below to build and run the sample.

**To build and run the Multiplayer sample**

1. In the Project Configurator, make **MultiplayerSample** the active project.

1. Run the following command:

```
   lmbr_waf configure
   ```

1. Run the command below, which builds the entire profile for whichever Visual Studio version you have.

```
   lmbr_waf build_win_x64_vs2017_profile -p all
   ```

1. Launch the `MultiplayerSampleLauncher.exe` file out of your default bin directory.
   + For Visual Studio 2017, use the `Bin64vc141.Dedicated` directory.
   + For Visual Studio 2019, use the `Bin64vc142.Dedicated` directory.

### MultiplayerLobby

GridMate networking drives the multiplayer lobby this level demonstrates. As it stands, the level handles these tasks:
+ Creates a server
+ Displays a list of servers on the local LAN
+ Connects to a server

**To create a server**

1. Type a server name into the **Create a Server** form.

1. Click **Create Server**.

Hosting begins and the chosen map loads.

**To connect to a server**

1. Locate your server in the server browser list. Should it not show up, click **Refresh**.

1. Pick your server by clicking the row carrying its name.

1. Click **Connect**.

### Game Overview

At heart the Multiplayer sample is an arcade space shooter. Every player pilots a ship through a sprawling asteroid field, weaving among the rocks and trying to wreck as many as they can to climb the scoreboard. Taking out rival players earns bonus points, while each death costs you some. On top of the danger from asteroids and other players, gravity wells dotted across the map can pull players in and pin them — and getting caught in one kills you on the spot.

Every time a ship spawns, one of three ship types is handed out at random:
+ **Fighter** – A middle-of-the-road space ship.
+ **Speeder** – Quicker and nimbler than the rest, though that comes at the cost of durability.
+ **Rammer** – A tougher, weaponless ship made for plowing into asteroids to break them apart. It's fast but handles poorly.

Destroying certain asteroids drops collectibles that grant a brief power-up bonus. Those power-ups cover things like extra damage versus particular targets, a longer power-up duration, and added protection from certain damage sources.

### Game Controls

Controls for keyboards, controllers, and touch interfaces are listed in the tables below.

**Keyboard**

| Key | Action |
| --- | --- |
| WASD keys | Move the ship relative to the screen (W is always up, S is always down, and so forth). |
| Arrow left, arrow right | Rotate the ship clockwise or counterclockwise. |
| Spacebar | Fire the ship's weapon (if applicable). |
| Tab (hold) | Open the Player Stats window. |

**Controller**

| Control | Action |
| --- | --- |
| Left joystick | Move the ship in absolute terms relative to the screen. |
| Right joystick | Rotate the ship clockwise or counterclockwise. |
| Right shoulder button | Fire the ship's weapon (if applicable). |
| Back button (hold) | Open the Player Stats window. |

**Touch interface**

| Control | Action |
| --- | --- |
| Virtual joystick (left side of screen, no visual indication) | Move the ship in absolute terms relative to the screen. |
| Virtual joystick (right side of screen, no visual indication) | Rotate the ship clockwise or counterclockwise. |

**Notes**
+ The instant you start moving with either virtual joystick, the ship opens fire (if applicable).
+ You can also reach these controls with the mouse (click to touch).
+ Firing manually halts the automatic firing until your next input on one of the virtual joysticks.

### **Game CVars**

The console variables below are available for use with the game.

**`mps_AISteeringDebug`**
Determines whether the bot's debug drawing information gets drawn.

**`mps_ControllerType number`**
Sets which kind of `PlayerController` the client uses to drive the ship it's assigned. *number* can take the values shown in the following table:
****
[[See the AWS documentation website for more details]]

**`mps_DrawBucketSystem`**
Determines whether the bucket system's debug information gets drawn.

**`mps_SpawnTag`**
Sets which ship spawns for a player when that player spawns a ship. The possible values appear in the table below.
****
[[See the AWS documentation website for more details]]

**`mps_UserName`**
Sets the name shown for the client in game elements like the scoreboard or action notifications.

### Creating a Dedicated Server

To stand up a dedicated server for the game, work through the steps below.

**To create a dedicated server**

1. In the Project Configurator, make **MultiplayerSample** the active project.

1. Type the following command:

```
   lmbr_waf configure
   ```

1. Type the command below, which builds the entire profile for whichever Visual Studio version you have:

```
   lmbr_waf build_win_x64_vs2017_profile -p all
   ```

1. Type the command below, which builds `game_and_engine` in `profile_dedicated` for whichever Visual Studio version you have:

```
   lmbr_waf build_win_x64_vs2017_profile_dedicated –p game_and_engine
   ```

1. Launch the `MultiplayerSampleLauncher_Server.exe` file out of your default bin directory.
   + For Visual Studio 2017, use the `Bin64vc141.Dedicated` directory.
   + For Visual Studio 2019, use the `Bin64vc142.Dedicated` directory.

### Supported Platforms

A range of client and server platforms currently support the Multiplayer sample.

**Clients**
The playable client platforms below are supported:
+ Windows (Visual Studio 2017 or Visual Studio 2019)
+ Android
+ iOS

**Dedicated Server Platforms**
The dedicated server platforms below are supported:
+ Windows (Visual Studio 2017 or Visual Studio 2019)
+ Linux (Ubuntu)

### About Self-Signed Certificates in the Multiplayer Sample

On Windows, the Multiplayer sample switches on client-side self authentication backed by a [self-signed certificate] that the build script produces per user. A few things are worth bearing in mind about that certificate:
+ It isn't an official certificate. To ship a game to the public, you'll need to swap it for a [public key certificate].
+ On macOS and Linux, self-signed certificates have to be generated by hand.
+ On macOS and Linux, the Multiplayer sample comes with these limits:
  + macOS: Only iOS client builds are possible.
  + Linux: Only dedicated server builds are possible.

### Troubleshooting

Here are a handful of tips for sorting out connection trouble.
+ When clients can't find a server, confirm the server and client share a subnet so UDP discovery can work.
+ When clients can't reach a server, confirm the server and client are relying on the same key and certificate files.
+ Attempting to host or join a session may surface one of these error messages:

```
  Invalid Secure Socket configuration given for hosting a session.
  Ensure that a Public and Private key are being supplied.
  ```

```
  Invalid Secure Socket configuration given for joining an encrypted session.
  Ensure that a Certificate Authority is being supplied.
  ```

Clear these up by carrying out one of the following:
  + Run the `lmbr_waf configure` command to produce a set of certificates.
  + Drop your own suitably named certificates into the `MultiplayerSample/certificates` directory.

For more on self-signed certificates, see **Encryption** within the [Multiplayer Sample Network Features](sample-project-multiplayer-enhanced-network-features.md) section, along with [About Self-Signed Certificates in the Multiplayer Sample](#sample-project-multiplayer-enhanced-self-signed-certificates).

**Topics**
+ [Building and Running the Sample](#sample-project-multiplayer-enhanced-building-and-running)
+ [MultiplayerLobby](#sample-project-multiplayer-enhanced-multiplayerlobby)
+ [Game Overview](#sample-project-multiplayer-enhanced-overview)
+ [Game Controls](#sample-project-multiplayer-enhanced-controls)
+ [**Game CVars**](#sample-project-multiplayer-enhanced-game-cvars)
+ [Creating a Dedicated Server](#sample-project-multiplayer-enhanced-creating-a-dedicated-server)
+ [Supported Platforms](#sample-project-multiplayer-enhanced-supported-platforms)
+ [About Self-Signed Certificates in the Multiplayer Sample](#sample-project-multiplayer-enhanced-self-signed-certificates)
+ [Troubleshooting](#sample-project-multiplayer-enhanced-troubleshooting)
+ [Multiplayer Sample Gameplay Architecture](sample-project-multiplayer-enhanced-architecture.md)
+ [Multiplayer Sample Network Features](sample-project-multiplayer-enhanced-network-features.md)

## Adding Variable References in Script Canvas Nodes

### Adding Variable References in Script Canvas Nodes

First appearing in Lumberyard v1.24, **variable references** offer a shortcut for getting and setting variable values right from the Script Canvas nodes that consume them. To turn any data pin into a variable reference, drop a variable onto that pin straight out of the **Variable Manager**.

**To create a variable reference**
+ Drag a variable out of the Variable Manager onto a data input pin for an input reference, or onto a data output pin for an output reference.
![[Create a variable reference by dragging a variable from Variable Manager onto a Script Canvas node's data pin.]]

An input reference behaves just like a **Get** variable node, reading the variable's value at the moment the node runs.

An output reference behaves just like a **Set** variable node, writing that slot's output to the named variable at the moment the node runs.
**Note**
Renaming the variable still works while variable references to it exist. You may, though, find that the new variable name doesn't show up right away in the nodes that hold the reference. To refresh how the node displays its variable name references, hover over the node with your pointer, or close and reopen Script Canvas.

**To select a different variable reference**

1. Click the gear button next to the variable name on the data pin.

1. Pick a different variable from the list.
![[Change the variable in a variable reference by choosing the gear button next to the variable name on the data pin and selecting a different variable from the list.]]

**To convert a variable reference back to a value or into a variable node**
+ Do one of the following:
  + Double-click the data pin name to flip between a reference and a value.
  + Right-click the data pin and pick **Convert to Value** to put that data pin back to a value.
  + Right-click the data pin and pick **Convert to Variable Node** to make a **Get** variable node from a data input pin, or a **Set** variable node from a data output pin.
![[Convert a variable reference back to a value or to a variable node by right-clicking on the data pin and choosing from the Convert options.]]

**To convert a data pin into a variable reference**

1. Do one of the following:
   + Double-click the data pin name to flip between a value and a reference.
   + Right-click the data pin and pick **Convert to Reference**.
![[Convert a data pin to use a variable reference by right-clicking on the pin and choosing Convert to Reference.]]

1. Use the gear button beside the variable name field that shows up and choose a variable to reference.
**Tip**
A faster route to a variable reference is dragging a variable from the **Variable Manager** onto the data pin.

**To convert a variable node into a variable reference**
+ Do one of the following:
  + Right-click a **Get** variable node and pick **Convert to References**. That turns the node into a variable reference on the node that follows it.
**Note**
When the **Get** variable node's data output isn't wired to another node, the variable node gets deleted.
  + Right-click a **Set** variable node and pick **Convert to References**. That turns the node into a variable reference on the node that precedes it.
**Note**
When the **Set** variable node's data input isn't wired to another node, the variable node gets deleted.
![[Convert a variable node into a variable reference on a data pin by right-clicking on the variable node and choosing Convert to References.]]

## Programmer Guide

### Programmer Guide

This section is where you can build a deeper grasp of how Script Canvas fits together with the rest of Lumberyard, and pick up how to write your own custom nodes that Script Canvas graphs can then use.

## Script Canvas Basic Sample

### Script Canvas Basic Sample

Bundled into the Script Canvas Basic Sample are five Script Canvas scripts, each demonstrating one of the following gameplay functions:
+ Basic player controller
+ Ballistic projectile
+ Door that opens based on a trigger volume
+ Light that toggles based on a trigger volume
+ Flickering light

![[Use the Script Canvas Basic Sample level to get started with gameplay functions.]]

**To see the Script Canvas graphs**

1. From Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. Inside the **Script Canvas** editor, choose **File**, **Open**.

1. Browse to the `lumberyard_version\dev\SamplesProject\Levels\Samples\ScriptCanvas_Sample\ScriptCanvas_Basic_Sample\ScriptCanvas` directory.

1. Open any one of the Script Canvas scripts:
   + `doortriggerarea.scriptcanvas`
   + `flickerlight.scriptcanvas`
   + `lumbertankcontrols.scriptcanvas`
   + `projectile.scriptcanvas`
   + `togglelight.scriptcanvas`

**To play the game**
Do the following:
+ Press **Ctrl+G** to start the level.
+ Drive the tank like so:
  + Press **W** to go forward and **S** to back up.
  + Press **A** to turn left and **D** to turn right.
  + Move the mouse pointer to steer the camera.
  + Use the left mouse button to fire the tank's gun.
+ Open the door by driving up to it or shooting it.
+ Switch the light off by driving up to it.
+ Switch the light on by driving away from it.
+ Press **Esc** to leave the level.

![[Image NOT FOUND]]

For more on working with Script Canvas graphs, see [Creating Gameplay with Script Canvas](script-canvas-intro.md).

## Commenting Nodes

### Commenting Nodes

Annotating a script with comments lets you document how it behaves.

**Contents**
+ [Adding Comment Nodes](#adding-comment-nodes)
+ [Adding Block Comment Nodes](#adding-block-comment-nodes)
+ [Changing Comment Node Font Settings](#change-font-settings-for-comments)

### Adding Comment Nodes

Think of a **Comment** node as a free-floating text block you can reposition anywhere on the **Script Canvas** editor canvas.

**To add a Comment node to your script**

1. Inside the **Script Canvas** editor, take either of these routes:
   + From the **Node Palette**, click **Utilities**, then drag the **Comment** node onto your script.
   + Alternatively, right-click your script and pick **Add Comment**.

1. Double-click the node, then type in your description.
![[Use the Comment node to add useful notes about your script.]]

1. Removing a **Comment** node can be done either way:
   + Highlight the node and hit **Delete**.
   + Or right-click it and pick **Delete Node**.

### Adding Block Comment Nodes

A **Block Comment** node works much like the **Comment** node, with the added ability to wrap other nodes so you can split a script into labeled sections. Dropping nodes inside a **Block Comment** node lets you mark off a region or color-code the parts of your script.

**To add a Block Comment node to your script**

1. Inside the **Script Canvas** editor, choose one of the following:
   + From the **Node Palette**, click **Utilities** and drag the **Block Comment** node onto your script.
   + Right-click the canvas and pick **Create Block Comment**.
   + With several nodes already selected, right-click the canvas and pick **Create Block Comment for Selection**.

1. On the **Block Comment** node, double-click its header and type a description.

1. Resize the node by dragging its corners.

1. Pull your nodes into the **Block Comment** node, or stretch the **Block Comment** node out so it encloses them.
**Example**

Below, a **Block Comment** node groups several other nodes together.
![[Use the Block Comment node to organize the nodes in your script.]]

1. Dragging the **Block Comment** node header relocates everything at once — every node held inside moves with it.

1. To delete the node, take either route:
   + Select the **Block Comment** node header and press **Delete**.
   + Right-click the **Block Comment** node header and pick **Delete Node**.
**Note**
The nodes contained within the **Block Comment** node stay in place.

### Changing Comment Node Font Settings

Adjusting font settings on comment nodes is a handy way to label and organize a script. Whatever you set applies across the whole comment — there's no way to format individual portions separately.

**To change the font settings for comment nodes**

1. In the **Script Canvas** editor, choose **View**, **Node Inspector**.

1. Then do one of the following:
   + With a **Comment** node, select the node itself.
   + With a **Block Comment** node, select its header.

1. From the **Node Inspector**, the following adjustments are available:
![[Use the Node Inspector to change font settings for comment nodes.]]
   + **Comment** – Enter the comment text for the node.
   + **Font Color** – Enter a value, or pick a color with the **Color Picker**.
   + **Font Family** – Enter a font family name, for instance Arial.
   + **Pixel Size** – Sets the size of the font.
   + **Weight** – Sets how heavy the font is, such as bold.
   + **Style** – Sets the font style, such as italics.
   + **Vertical Alignment** – Sets how the comment aligns vertically, for example bottom.
   + **Horizontal Alignment** – Sets how the comment aligns horizontally, for example center.
   + **For Block Comment Frame** – Enter a value, or pick a color with the **Color Picker**.

## Adding Bookmarks for Script Canvas

### Adding Bookmarks for Script Canvas

A bookmark marks a particular spot on your Script Canvas graph so you can jump straight back to it with a keystroke. Picture a sprawling character-controller script split into movement, camera, and per-attack sections: drop a bookmark on each one, then tap its shortcut to snap the view to that part.

![[Simple Script Canvas script with bookmarks added to various nodes.]]

**To add a bookmark**

1. Within your script, move to the node or view you have in mind.

1. Press **Ctrl+1** (or any of **2** through **9**) to set a bookmark. A colored icon shows up on the script.

**To snap the graph view to a bookmark**
+ Hit **1** through **9** to jump the graph view to that bookmarked spot.

**To manage your bookmarks**

1. In the **Script Canvas** editor, choose **View**, **Bookmarks**.

1. From the **Bookmarks** window, you have these options:
   + Search by bookmark name.
   + Double-click a bookmark and type a new name.
   + Click **Create** to drop a bookmark at wherever you currently are.
   + Highlight a bookmark and click **Delete** to get rid of it.
   + Bind as many as nine keyboard shortcuts to your bookmarks. For a bookmark with no shortcut assigned, just click it in the **Bookmarks** pane to go there.
   + Double-click a shortcut and pick a new number.
**Note**
Should you assign a number already taken by another shortcut (say, 5), a dialog box pops up. Click **Yes** if you want the earlier shortcut overwritten.
