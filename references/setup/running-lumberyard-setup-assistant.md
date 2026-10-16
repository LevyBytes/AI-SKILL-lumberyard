# Running Lumberyard Setup Assistant: Running Lumberyard Setup Assistant

<a id="source-running-lumberyard-setup-assistant"></a> <a id="source-running-lumberyard-setup-assistant-1"></a>

**Note**
Confirm the following before you run Lumberyard Setup Assistant:
`3rdParty.txt` file appears in the `lumberyard_version\3rdParty` directory
`engineroot.txt` appears in the `lumberyard_version\dev` directory
Without these files, Lumberyard Setup Assistant cannot correctly detect third-party software and SDKs.

**To use Lumberyard Setup Assistant**

1. Launch Lumberyard Setup Assistant however you like:
   + From the desktop, double-click the **Setup Assistant** icon
   + Go to the `lumberyard_version\dev\Tools\LmbrSetup\Win` directory and double-click `SetupAssistant.exe`

1. Within the **Custom Install** box, click **Customize**.

1. Confirm that the engine root path is right.

1. On the **Get started** page, pick what you intend to do:
   + **Run your game project**
   + **Run the Lumberyard Editor and tools** – Use Lumberyard Editor to create a game
   + **Compile the game code*** – Compile the game code to include any changes that you have made
   + **Compile the engine and asset pipeline*** – Compile the engine code and asset pipeline to include any changes that you have made
   + **Compile the Lumberyard Editor and tools*** – Compile Lumberyard tools to include any changes that you have made
   + **Compile for Android devices***
   + **Setup for Linux Dedicated Server***
**Note**
From Lumberyard version 1.23 onward, creating new projects requires that you select the options below:
**Run your game project**
**Run the Lumberyard Editor and tools** – Use Lumberyard Editor to create a game
**Compile the game code*** – Compile the game code to include any changes that you have made
**Compile the engine and asset pipeline*** – Compile the engine code and asset pipeline to include any changes that you have made
**Compile the Lumberyard Editor and tools*** – Compile Lumberyard tools to include any changes that you have made
*Choosing any of these options may oblige you to take extra steps, such as installing Microsoft Visual Studio. When that's the case, the steps appear on the **Install software** and **Required SDKs** pages. Follow Lumberyard Setup Assistant's prompts to fetch any missing software and third-party SDKs.

These capabilities can also be created, enabled, and disabled from the command line. For more information, see Using Lumberyard Setup Assistant Batch and Lmbr.exe.

1. Select **Visual Studio 2017** or **Visual Studio 2019**.
**Note**
We suggest selecting just *one* Visual Studio version — the one you'll compile your projects with. Enable both and you'll be prompted to pick a compiler whenever you rebuild your project in Project Configurator.
**Note**
Choosing a Visual Studio version here enables it as a build platform and allows a Visual Studio solution to be generated for that version. For more on the build settings specific to Visual Studio, see Waf User Options and Settings.
**Note**
For more on installing and configuring Visual Studio for Lumberyard, see Developer tools.

1. Click **Next**.

1. Work through the instructions on each page.

1. After the software and SDKs are installed, the **Summary** page reports on your Lumberyard environment. From there, choosing **Launch Editor** opens the Lumberyard Editor. To pick an existing project or start a fresh one, choose **Configure project**, which opens Project Configurator. For more on configuring your project, see Creating Lumberyard projects.
