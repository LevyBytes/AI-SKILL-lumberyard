# Configuring your Project for Virtual Reality

<a id="source-configuring-your-project-for-virtual-reality-previewing-your-virtual-reality-project-using-the-waf-artifacts-cache-waf-commands-and-options-"></a> <a id="source-overview"></a> <a id="source-configuring-your-project-for-virtual-reality"></a> <a id="source-configuring-your-project-for-virtual-reality-1"></a>

Turn on virtual reality for supported head-mounted displays (HMDs) by adding one or more of the Virtual Reality gems offered in Lumberyard Editor. The gem(s) can go into new or existing projects. Add more than one and the system figures out on its own which HMD is plugged in, then runs the matching gem code to drive that specific HMD and any virtual reality (VR) controllers tied to it.

Supported HMDs include:
+ **Oculus** – Oculus Rift HMD
+ **OpenVR** – HTC Vive HMD

**Note**
The **NullVR** Gem lets you run your level through the HMD framework with no VR device attached, which comes in handy for VR graphics debugging. For more information about this Gem, see [NullVR Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-nullvr.md).

**To add the Virtual Reality Gem(s)**

1. Open the **Project Configurator** by way of the **Lumberyard Setup Assistant**.

1. Pick the project you'd like to add the Virtual Reality Gem to, or spin up a new one, then click **Set as Default**.

1. Below the project name, click **Enable Gems**.

1. Type **VR** into the search tool, then turn on the **HMD Framework** Gem along with one or more of the Virtual Reality gems:
   + **Oculus**
   + **OpenVR**
   + **NullVR**
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-configuring.md)

1. Click **Save**.

1. With the gem(s) enabled, you'll need to [build your project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md) before they show up in Lumberyard Editor.
