# Upgrading Wwise LTX to the Full Version: Upgrading Wwise LTX to the Full Version, Upgrading the SDK

<a id="source-upgrading-wwise-ltx-to-the-full-version"></a> <a id="source-upgrading-wwise-ltx-to-the-full-version-1"></a> <a id="source-upgrading-the-sdk"></a>

Moving from Wwise LTX up to the full version of Wwise is a matter of working through the procedures collected in this topic.

**Topics**
+ [Upgrading the SDK](upgrading-the-sdk.md)
+ [Upgrading Your Project](upgrading-your-project.md)
+ [Upgrading Your Soundbanks](upgrading-your-project.md)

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

1. Configure WAF and build the project. For more information, see [Building Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md).
