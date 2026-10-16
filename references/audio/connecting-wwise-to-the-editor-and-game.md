# Connecting Wwise to the Editor and Game: Connecting Wwise to the Editor and Game

<a id="source-connecting-wwise-to-the-editor-and-game"></a> <a id="source-connecting-wwise-to-the-editor-and-game-1"></a>

A remote link between Wwise and Lumberyard can be set up for the debug and profile builds of your Lumberyard project. Out of the box this feature is switched off. Take note that remote connecting isn't supported for performance and release builds.

**To enable remote connection**

1. Using a text editor, create a file inside the `lumberyard_version\dev` directory and call it `user.cfg`.

1. Open that file and key in the following parameter and value: **s_WwiseEnableCommSystem=1**.

1. Save it.

1. Start up your game or Lumberyard Editor.
**Note**
Should your game or Lumberyard Editor already be running, close it and reopen it.

1. Launch the Wwise Authoring Tool and open the Wwise project tied to your game.

1. Over in the Wwise Authoring Tool, click the toolbar's **Connect to Remote Platform** icon: [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-wwise-connecting-editor-game.md)

A roster of computers you can connect to shows up in the **Remote Connections** dialog.

1. Highlight the `Localhost` entry and click **Connect**. As a check that the connection took, watch for the "Connected to" text in the Wwise toolbar.
**Note**
`Localhost` stands for whichever game or Lumberyard Editor instance is running on your own machine with remote connection switched on.

1. From here you can edit parameters live, mute or solo objects or sounds, and adjust effects right in the Wwise project. With the remote connection live, the changes are audible at once. Beyond profiling, remote connecting also lends itself to debugging.

For anything further on working with the remote connection, along with handy tips, turn to the documentation that ships with Wwise.
