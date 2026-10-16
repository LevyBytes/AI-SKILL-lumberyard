# Setting up Wwise LTX

<a id="source-setting-up-wwise-ltx"></a> <a id="source-setting-up-wwise-ltx-1"></a> <a id="source-installing-wwise-ltx-authoring-tool"></a> <a id="source-running-the-wwise-ltx-authoring-tool"></a> <a id="source-accessing-wwise-ltx-documentation"></a>

Bundled into Lumberyard is Audiokinetic Wwise LTX, an exclusive, free edition of the Audiokinetic Wwise audio middleware. Wwise LTX lets sound designers and composers craft rich soundscapes for your games while working separately from the engineering team.

Does your game call for advanced features? You can step up to the full version of Wwise. For more information, see [Upgrading Wwise LTX to the Full Version](upgrading-wwise-ltx-to-the-full-version/upgrading-the-sdk.md).

**Topics**
+ [Installing Wwise LTX Authoring Tool](setting-up-wwise-ltx.md)
+ [Running the Wwise LTX Authoring Tool](setting-up-wwise-ltx.md)
+ [Accessing Wwise LTX Documentation](setting-up-wwise-ltx.md)

### Installing Wwise LTX Authoring Tool

Authoring sounds for your game with Wwise LTX starts with installing the Wwise LTX Authoring Tool.

**To install Audiokinetic Wwise LTX Authoring Tool**

1. Run [Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md).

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

For more on setting up Wwise for your game project, see [Setting up a Wwise Project](setting-up-a-wwise-project/creating-a-wwise-project.md).

### Accessing Wwise LTX Documentation

You can reach the Wwise LTX documentation from inside the Wwise Authoring Tool.

**To access Wwise LTX documentation**

1. Run the **Wwise LTX Authoring Tool**.

1. From the **Help** menu, choose **Wwise Help**.
