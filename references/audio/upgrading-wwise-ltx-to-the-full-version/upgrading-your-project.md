# Upgrading Wwise LTX to the Full Version: Upgrading Your Project, Upgrading Your Soundbanks

<a id="source-upgrading-your-project"></a> <a id="source-upgrading-your-soundbanks"></a>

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
