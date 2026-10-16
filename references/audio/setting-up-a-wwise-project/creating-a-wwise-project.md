# Setting up a Wwise Project: Setting up a Wwise Project, Creating a Wwise Project, Generating New Soundbanks

<a id="source-setting-up-a-wwise-project"></a> <a id="source-setting-up-a-wwise-project-1"></a> <a id="source-creating-a-wwise-project"></a> <a id="source-generating-new-soundbanks"></a>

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

1. On the **SoundBanks** tab, within the **SoundBank Paths** section, edit the **SoundBank Folder**, choose the `wwise` directory you made back in [Creating a Wwise Project](creating-a-wwise-project.md), then click **OK**.

1. On Wwise LTX, click **Generate Soundbank**.

On the Wwise full version:

1. Hit **F7** to bring up the **SoundBank Manager Layout**.

1. With no soundbanks present, you'll need to make one.

For a soundbank, select all of **SoundBanks**, **Platforms**, and **Languages**.

1. Click **Generate**.

1. Confirm the soundbank generation worked. To check, browse to the `lumberyard_version\dev\game_project\Sounds\wwise` directory and make sure an `Init.bnk` file plus other `.bnk` or `.wem` files are present.

For details on mapping soundbanks to ATL preloads so Lumberyard can load them, see [Using the Audio Controls Editor](../using-the-audio-controls-editor.md).
