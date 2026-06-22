# Vr Lua Functions, Restoring The Default Layout For Lumberyard Editor, Using The Viewport, Tutorial Getting Started With Multiplayer ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: VR Lua Functions; Restoring the Default Layout for Lumberyard Editor; Using the Viewport; Tutorial: Getting Started with Multiplayer; Cloth simulation constraints.

## VR Lua Functions

### VR Lua Functions

Lua bindings let you drive head-mounted display (HMD) devices that deliver Virtual Reality (VR) experiences from code.

For general information on configuring your Lumberyard game project for VR, see [Create virtual reality projects in Lumberyard](virtual-reality.md).

### Global Functions

The functions below expose programming interfaces for HMD devices.

****

| Function | Description |
| --- | --- |
| HMDDeviceRequestBusSender HMDDeviceRequestBusSender(EntityId) | Hands back an HMDDeviceRequestBusSender object wired to the given entity. For more information, see [HMDDeviceRequestBus](#lua-scripting-ref-vr-hmddevicerequestbussender-object). |
| ControllerRequestBusSender ControllerRequestbusSender(EntityId) | Hands back a ControllerRequestBusSender object wired to the given entity. For more information, see [ControllerRequestBus](#lua-scripting-ref-vr-controllerrequestbussender-object). |

### HMDDeviceRequestBus

Holds functions that report on an HMD and govern its pose and tracking level.

****

| Function | Description |
| --- | --- |
| Bool IsInitialized() | Yields true once an HMD has initialized on the bus; yields false when none is connected or initialization failed. |
| Void RecenterPose() | Treats whichever way the HMD currently points as forward. |
| Void OutputHMDInfo() | Writes the details of the connected HMD (held in the HMDDeviceInfo object) out to the console and log file. |
| Void SetTrackingLevel(int) | Picks the HMD's tracking level. Pass 0 for head-level tracking (player standing); pass 1 for floor-level tracking (player seated or on the floor). |
| HMDDeviceInfo GetDeviceInfo() | Yields an HMDDeviceInfo object describing a connected HMD. For more information, see [struct HMDDeviceInfo](#lua-scripting-ref-vr-struct-hmddeviceinfo). |
| TrackingState GetTrackingState() | Yields a TrackingState object holding the latest tracking data for a connected HMD. For more information, see [struct TrackingState](#lua-scripting-ref-vr-struct-trackingstate). |

### ControllerRequestBus

Reports status details for an HMD controller.

****

| Function | Description |
| --- | --- |
| Bool IsConnected(int controllerIndex) | Yields true when the named controller is connected, false otherwise. Use 0 for the left controller and 1 for the right. |
| TrackingState GetTrackingState(int controllerIndex) | Yields a TrackingState object holding tracking data for a connected controller. Use 0 for the left controller and 1 for the right. For more information, see [struct TrackingState](#lua-scripting-ref-vr-struct-trackingstate). |

### struct HMDDeviceInfo

Holds details about a device that show up on screen once that device is detected.

****

| Field | Description |
| --- | --- |
| String productName | The connected HMD's name. Defaults to nullptr. |
| String manufacturer | The name of the firm that built the connected HMD. Defaults to nullptr. |
| Int renderWidth | The HMD's render width in pixels, usually half the device's full resolution since rendering happens per eye. Defaults to 0. |
| Int renderHeight | The render height, in pixels, for one HMD eye. Defaults to 0. |
| Float fovH | The horizontal field of view across both eyes, in radians. Defaults to 0.0f. |
| Float fovV | The vertical field of view, in radians. Defaults to 0.0f. |

### struct TrackingState

Keeps position and connection-state data for the HMD. While an HMD is running, individual parts of it may drop offline or come back online—a controller might disconnect, or the HMD might briefly lose rotational tracking, for example. Consult `TrackingState` to find out which portion of the pose is presently valid.

****

| Field | Description |
| --- | --- |
| PoseState pose | The HMD's position and orientation expressed in object space. For more information, see [struct PoseState](#lua-scripting-ref-vr-struct-posestate). |
| DynamicsState dynamics | Carries the present physics-dynamics state for the device, including linear velocity, angular velocity, and acceleration. For more information, see [struct DynamicsState](#lua-scripting-ref-vr-struct-dynamicsstate). |
| Int statusFlags | A bit field encoding the current tracking state. For bit flags, see the [enum HMDStatus](#lua-scripting-ref-vr-enum-hmdstatus). |

### struct PoseState

One particular pose of the HMD device. Every HMD has its own scheme for describing where it sits in three-dimensional space. This structure provides a shared data set bridging a connected device and the rest of the system. Every value lives in a local coordinate space.

****

| Field | Description |
| --- | --- |
| Quaternion orientation | A quaternion giving the HMD's present orientation in object space. |
| Vector3 position | A three-dimensional vector giving the HMD's present position in object space, offset from the centered pose. |

### struct DynamicsState

The dynamics—accelerations and velocities—of the current HMD. Plenty of HMDs can track how VR devices are moving so the system can predict ahead. Velocities and accelerations aren't supported on every device. Every value lives in a local coordinate space.

****

| Field | Description |
| --- | --- |
| Vector3 angularVelocity | A three-dimensional vector giving angular velocity in object space. |
| Vector3 angularAcceleration | A three-dimensional vector giving angular acceleration in object space. |
| Vector3 linearVelocity | A three-dimensional vector giving linear velocity in object space. |
| Vector3 linearAcceleration | A three-dimensional vector giving linear acceleration in object space. |

### enum HMDStatus

The following code shows the status flags for HMDStatus.

```
enum HMDStatus
{
    HMDStatus_OrientationTracked = BIT(1),
    HMDStatus_PositionTracked = BIT(2),
    HMDStatus_CameraPoseTracked = BIT(3),
    HMDStatus_PositionConnected = BIT(4),
    HMDStatus_HmdConnected = BIT(5),
    HMDStatus_IsUsable = HMDStatus_HmdConnected | HMDStatus_OrientationTracked,
    HMDStatus_ControllerValid = HMDStatus_OrientationTracked | HMDStatus_PositionConnected,
};
```

## Restoring the Default Layout for Lumberyard Editor

### Restoring the Default Layout for Lumberyard Editor

After customizing your workspace, you can roll Lumberyard Editor back to its default layout. This returns your editors, tools, and windows to the view you first saw when Lumberyard Editor opened. The default layout can be restored whenever you like.

**Contents**
+ [Restoring the Component Entity Layout](#lumberyard-editor-restore-default-layout)
+ [Restoring the Legacy Layout](#lumberyard-editor-restore-legacy-layout)

### Restoring the Component Entity Layout

Lumberyard Editor's default view is the component entity layout. Should you customize your settings and tools, you can bring back that default layout for Lumberyard Editor.

**To use the component entity layout (default)**
+ In Lumberyard Editor, do one of the following:
  + Click **View**, **Layouts**, **Component Entity Layout**.
  + Click **View**, **Layouts**, **Restore Default Layout**.

The following example shows the component entity layout in Lumberyard Editor:
![[Component entity layout in Lumberyard Editor.]]

**Note**
Returning Lumberyard Editor to the default layout leaves the layout of individual tools, such as the **Script Canvas** editor or the **Particle Editor**, untouched.
Turning on the CryEntity Removal gem switches off every [legacy] feature in Lumberyard Editor. Those legacy features are slated for eventual removal. Enable that gem and the legacy layout view disappears from Lumberyard Editor. For more information, see [CryEntity Removal Gem](gems-system-cryentity-removal-gem.md).

### Restoring the Legacy Layout

As long as the CryEntity Removal gem stays off, you can return to the legacy layout.

**To use the legacy layout**
+ In Lumberyard Editor, click **View**, **Layouts**, **Legacy Layout**.

The following example shows the legacy layout in Lumberyard Editor:
![[Legacy layout in Lumberyard Editor.]]

For finer control over restoring Lumberyard Editor settings, you can remove the relevant keys from the Windows registry.

**Important**
Be careful when editing the Windows registry. Failing to follow the steps closely can leave you with a corrupt Windows installation.

**To edit the Windows registry**

1. From your Windows desktop, click **Start**, then type **regedit** in the search box.

1. In the **Registry Editor**, navigate to `HKEY_CURRENT_USER\Software\Amazon\Lumberyard\Editor`.

1. Right-click the `fancyWindowLayouts` and `mainWindowLayouts` folder icons and pick **Delete**. That clears the custom layout settings you've saved for Lumberyard Editor.

Your default settings come back the next time Lumberyard Editor starts.

## Using the Viewport

### Using the Viewport

What the engine renders for your scene shows up in the viewport window, which Lumberyard Editor labels **Perspective**. Most level-building happens right here in the viewport: placing objects, shaping terrain, play-testing inside the editor, and building or interacting with assets. On top of that, flexible and dynamic tools are on hand to help you read the 3D relationships between a level's objects.

Across the **Perspective** header you'll find a search box, the field of view (FOV), screen ratio details, and toggles for showing or hiding debug information.

**Topics**
+ [Changing the Field of View (FOV)](#lumberyard-editor-viewport-view)
+ [Changing the Camera View](#lumberyard-editor-viewport-camera)

**To customize the viewport**

1. Inside Lumberyard Editor, right-click **Perspective** on the viewport title bar and pick **Configure Layout**.

1. Pick whichever layout you prefer from the **Layout Configuration** dialog box.

1. Commit your changes by clicking **OK**.

### Changing the Field of View (FOV)

The default camera's FOV is adjustable both for the Lumberyard Editor viewport and for your game's own camera. The steps below cover the default camera's FOV; for your game camera's FOV, refer to Camera.

**To change the default camera's FOV**

1. From Lumberyard Editor, open **Edit**, **Editor Settings**, **Global Preferences**.

1. Within the **Preferences** window, look under **Viewports** and click **General**.

1. Over in the right pane, locate **General Viewport Settings**, and for **Perspective View FOV** enter the value you want in degrees.

1. Commit your changes by clicking **OK**.

### Changing the Camera View

Positioning and orienting a camera in your game is quick with the **Viewport Camera Selector**. It lets you switch among all of your in-game cameras as well as the editor camera. Once you possess a camera, the editor's controls drive it.

**To possess the camera and move around**

1. Within Lumberyard Editor's **Perspective** viewport, pick an entity that has a **Camera** component, or add one if none exists.

1. Over in the **Entity Inspector**, beneath **Camera**, pick **Be this camera**. The editor then renders from that camera's point of view.
**Note**
Once you've chosen **Be this camera**, any view movement you make in the editor rewrites the camera entity's transform. While you possess a camera and pan around the viewport, the transform's position and orientation track those changes.

1. Do any of the following:
   + Change to the default view: In the **Entity Inspector**, under **Camera**, choose **Return to default editor camera**.
   + Choose another camera to possess in the **Viewport Camera Selector**.
   + Disable the **Viewport Camera Selector** controls by entering game mode (**Ctrl+G**).

## Tutorial: Getting Started with Multiplayer

### Tutorial: Getting Started with Multiplayer

This walkthrough takes you through building a basic multiplayer test game level. Along the way you'll bind an entity to the network and connect a client to the host. By the time you finish, you'll have a level holding a simple network-bound entity that's ready to run as a multiplayer game.

The tasks this tutorial covers are:
+ Create a level and add entities.
+ Bind an entity's **Transform** component to the network.
+ Connect a client to the server and verify network replication.

### Prerequisites

The assumptions for this tutorial are:
+ Amazon Lumberyard is installed.
+ You've set up a game project. For more information, see [Creating and Switching Game Projects](configurator-projects.md).
+ The **Multiplayer** gem is part of your game project. Lumberyard's [Project Configurator](configurator-intro.md) is where you enable it. With the gem turned on, [build your project](game-build-intro.md).

**Note**
Visual Studio 2017 is used throughout this tutorial.

**Topics**
+ [Prerequisites](#network-multiplayer-gs-prerequisites)
+ [Step 1: Creating a Level and Adding a Sphere and a Box](#network-multiplayer-gs-step-1-create-a-level-and-add-a-sphere-and-a-cube)
+ [Step 2: Binding Sphere Transform Components to the Network](#network-multiplayer-gs-step-2-binding-sphere-transform-components-to-the-network)
+ [Step 3: Connecting a Client to the Server](#network-multiplayer-gs-step-3-connect-a-client-to-the-server)
+ [Related Tasks and Tutorials](#network-multiplayer-gs-related-tasks-and-tutorials)
+ [Configuring the Multiplayer Sample for Amazon GameLift](network-multiplayer-gs-gamelift.md)

### Step 1: Creating a Level and Adding a Sphere and a Box

To begin, you'll create a level and set up a simple sphere and box so you have something to exercise Lumberyard's networking features against.

**To create a level, sphere, and box**

1. In the Lumberyard Project Configurator, pick a project with the Multiplayer gem turned on, then click **Set as default**.

1. Launch Lumberyard Editor, make a level, and give it a name.

1. Right-click in the Lumberyard Editor viewport and choose **Create entity**.

1. Keep the entity selected and click **Tools**, **Entity Inspector**. From the **Entity Inspector**, give the entity the name **CameraEntity**.

1. Click **Add Component**.

1. Pick the **Camera** component so it attaches to the entity.

1. Right-click in the Lumberyard Editor viewport and choose **Create entity**.

1. Keep the entity selected and use the **Entity Inspector** to name it **SphereEntity**.

1. From the **Entity Inspector**, click **Add Component**, **Rendering**, **Mesh**, which attaches a **Mesh** component to the **SphereEntity**.

1. Within the **Mesh** component, click the (**…**) icon beside **Mesh asset**.

1. In the **Pick Static Mesh** window, open **Engine**, **Objects**, **default**, and pick **`primitive_sphere.cgf`**.

1. Click **OK**.

1. Right-click in the viewport and choose **Create entity**.

1. Keep the entity selected and use the **Entity Inspector** to name it **BoxEntity**.

1. From the **Entity Inspector**, click **Add Component**, **Rendering**, **Mesh** so a **Mesh** component attaches to the **BoxEntity**.

1. Within the **Mesh** component, click the (**…**) icon beside **Mesh asset**.

1. In the **Pick Static Mesh** window, under **Engine**, **Objects**, **default**, choose **`primitive_cube.cgf`**.

1. Click **OK**.

1. Back in the viewport, select the **SphereEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Rigid Body Physics**.

1. Select the **BoxEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Rigid Body Physics**.

1. Select the **SphereEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Mesh Collider**.

1. Select the **BoxEntity**. From the **Entity Inspector**, click **Add Component**, **Physics**, **Mesh Collider**.

1. In the viewport, lift the sphere and box entities up above the plane so they have space to drop.

**To move the sphere and box entities above the plane**

1. In the viewport, select the entity.

1. On the **EditMode** toolbar, choose the **Move** icon.

1. On the **EditMode** toolbar, choose the **Constrain to Z Axis** icon.

1. Drag the item straight up in the viewport.

1. Within the **Entity Inspector**, in the **Rigid Body Physics** component, confirm that **At rest initially** is cleared. With it cleared, the sphere and box start simulating once the level loads.

You've now got two simple component entities with rigid body physics sitting in the level you built.

### Step 2: Binding Sphere Transform Components to the Network

With the starting level holding the sphere and the box in place, your next move is to bind the sphere's **Transform** component to the network. That lets the sphere's changes replicate over the network out to clients.

**To bind the sphere's transform to the network**

1. Select the sphere entity.

1. From the **Entity Inspector**, click **Add Component**, **Networking**, **Network Binding**. Putting the **NetBinding** component on the entity lets the host replicate the sphere's **Transform** component to every client.

1. With the sphere entity still selected, confirm in the **Transform** component that the **Network Sync**, **Sync to replicas** property is turned on.

You've now produced a server-authoritative sphere entity whose changes replicate across the network. The box, though, was never bound to the network, so any changes to it stay unreplicated.

### Step 3: Connecting a Client to the Server

Here you'll learn how to attach a client to the server instance and then watch your networked sphere behave.

**To connect a client game to the host game**

1. In Lumberyard Editor, choose **Game**, **Export to Engine**, or hit **Ctrl+E**, to export your level.

1. Launch the game launcher out of the `Bin` directory you're working from. Your launcher is named `your_game_project_nameLauncher.exe`.

For Visual Studio 2017, that directory is `lumberyard_version\dev\Bin64vc141\`.

For Visual Studio 2019, that directory is `lumberyard_version\dev\Bin64vc142\`.

1. Hit the **`** key (just above **Tab**) to bring up the console.

1. Enter the command map *MultiplayerTutorial*, where *MultiplayerTutorial* stands in for the name of the level you want to load.

1. Hit the **`** key to bring up the console. Enter the command mphost so your client hosts a network session.

1. Slide the first launcher window aside so the second one will be visible. Using the launcher once more, open a second copy of the game. Hit the **`** key to bring up the second console.

1. Enter the command sv_port 0 to point the client port at `0` (the ephemeral port).
**Note**
On one machine, only a single process may bind to a given port. So, to run more than one game process on the same machine (as this multiplayer sample does), ephemeral ports are required. The `sv_port` console variable picks the local machine's UDP port for the multiplayer sample, and `0` selects the ephemeral port. That lets two clients on the same machine communicate.

1. Enter the command mpjoin to join the host game. The sphere should appear synchronized by location on the client, whereas the box stays desynchronized and ends up at different locations on the client and the host.

You've now built a simple networked level successfully. From here you can use the **Network Binding** component to link clients to servers and keep entity transforms in sync.

### Related Tasks and Tutorials

You've put together a basic networking sample to watch networking take effect in Lumberyard. To learn what more you can fold into your game, see the following:
+  [Configuring the Multiplayer Sample for Amazon GameLift](network-multiplayer-gs-gamelift.md)
+ [Using Amazon GameLift]

## Cloth simulation constraints

### Cloth simulation constraints

This feature is in preview release and is subject to change.

Constraints cap how far cloth particles may move, which holds back mesh penetration and yields steadier cloth simulation results. Two constraint types exist in Amazon Lumberyard: **Motion constraints** and **Backstop**.

**Motion constraints** - Hold a simulated cloth particle inside a sphere-shaped region. That sphere sits relative to the matching unsimulated vertex position.

**Backstop** - Keep a simulated cloth particle out of a sphere-shaped region. That sphere sits relative to the matching unsimulated vertex position.

You set Motion constraints and Backstop properties by authoring vertex color streams for the mesh in a content tool such as Maya. At export time through **FBX Settings**, you choose which vertex color streams and color channels feed those properties in the **Cloth** modifier.

Both Motion constraints and Backstop properties act per vertex and work with **Actor** and **Mesh** components alike.

### Motion constraints

Motion constraints confine a simulated cloth particle to a sphere-shaped region centered on the matching vertex of the unsimulated mesh. The sphere's radius comes from the Motion Constraints value in the vertex color stream together with the **Max Distance**, **Scale** and **Bias** properties found in the **Motion constraints** group of the **Cloth** component.

When there is no vertex color stream, each vertex's Motion constraints default to **1.0**. Motion Constraints stream values run from **0.0** through **1.0**. A stream value of **0.0** pins the simulated particle exactly to its unsimulated mesh vertex.

The diagram below visualizes Motion constraints.

![[Motion constraint diagram for cloth simulation]]

### Backstop

Cloth colliders are just simple primitives, so there are cases where they cannot keep simulated cloth particles from poking through other meshes. **Backstop** lets you fine-tune particle behavior to handle exactly those cases.

Backstop keeps a simulated cloth particle out of a sphere-shaped region. The sphere is placed along the normal of the matching unsimulated mesh vertex via an offset property. Defining it needs color channels from a vertex color stream for both the sphere radius and its offset. The **Backstop Radius** and **Backstop Offset** values in the vertex color stream get scaled by the **Radius** and **Offset** values in the **Cloth** component **Backstop** properties.

Since any vertex color channel holds only values from **0.0** to **1.0**, the channel value standing for the **Backstop Offset** property is remapped onto a range from **-1.0** to **1.0**.

When the Backstop Offset vertex color value is **1.0**, it is scaled by the **Back Offset** property of the **Cloth** component, putting the backstop sphere behind the unsimulated mesh vertex.

When the Backstop Offset vertex color value is **0.0**, it remaps to **-1.0** and is scaled by the **Front Offset** property of the **Cloth** component, putting the backstop sphere in front of the unsimulated mesh vertex.

When the Backstop Offset vertex color value is **0.5**, it remaps to **0.0** and is scaled by the **Back Offset** property of the **Cloth** component, putting the backstop sphere right on the matching unsimulated vertex.

The Backstop Radius vertex color channel ranges from **0.0** to **1.0**. Setting **0.0** in that channel switches off the backstop for that vertex.

The diagram below visualizes Backstop.

![[Backstop diagram for cloth simulation]]
