# Synchronizing Animations Across a Network: Running the Samples Project in a Server and Client Configuration

<a id="source-running-the-samples-project-in-a-server-and-client-configuration"></a>

With the **Net Binding** and **Anim Graph Net Sync** components now on the Rin entity, you can verify the synchronization by launching the server and game launcher applications.

**To test the animation graph network synchronization**

1. Within Lumberyard Editor, pick **Game**, **Export to Engine**, or hit **Ctrl+E** so your level is exported to the Samples Project game launcher.

1. When the message box reporting **The level was successfully exported** appears, click **OK**.

1. Open a Windows command console pointed at the `lumberyard_version\dev\Bin` directory you're working with.
   + For Visual Studio 2017, the directory is `lumberyard_version\dev\Bin64vc141\`.
   + For Visual Studio 2019, the directory is `lumberyard_version\dev\Bin64vc142\`.

1. Launch the server with the following command:

```
   SamplesProjectLauncher.exe +mphost +map advanced_rinlocomotion
```

1. Hold on until the server game is up and the Rin character has rendered completely.

1. Hit **Alt+Tab** to switch back to the command prompt.

1. Launch and connect the client with the following command:

```
   SamplesProjectLauncher.exe +mpjoin
```

1. Hold on until the client game is up and the Rin character has rendered completely.

1. Hit **Alt+Tab** to switch back to the server application.

1. Drive the Rin character with these keys:
   + Press the **W**, **A**, **S**, and **D** keys to move forward, left, backward, and right, respectively.
   + Move the pointer to look around.
   + Press the left mouse button to attack.
   + Press the **Space** key to jump.

1. Watch how, whenever you drive Rin on the server side, that same character on the client side reproduces every movement in lockstep.

1. Over in the server application, press the backtick key (**`**) to bring up the console, then type **quit**.

1. Over in the client application, press the backtick key (**`**) to bring up the console, then type **quit**.


Prerequisites: [owning Synchronizing Animations Across a Network context](adding-animation-synchronization-to-an-entity.md).
