# Creating a Release App: Building Shader .Pak Files, Deploying Shader .Pak Files, Using Shader .Pak Files, Configuring the App Store Settings

<a id="source-building-shader-pak-files"></a> <a id="source-deploying-shader-pak-files"></a> <a id="source-using-shader-pak-files"></a> <a id="source-configuring-the-app-store-settings"></a>

The Remote Shader Compiler produces the shaders that get packed into your build. Run your app in profile or debug and look at every surface in your level so each shader permutation is captured. Because Lumberyard handles both GMEM 128 and GMEM 256 and compiles shaders at the highest version a device handles, you have to run your game on two devices — one supporting GMEM 128 and one supporting GMEM 256.

**To generate shaders for your iOS app**

1. Build, deploy, and run your game in profile or debug mode. For information, see [Building Your iOS App](../building-your-i-os-app/configure-a-game-project.md).

1. Inside the game, visit every area of every level so that all the shader permutations the game needs get generated. Quit the game once you're done.

**To build a shader .pak file**

1. Run the **Remote Shader Compiler**. For more information, see [Running the Remote Shader Compiler](../../rendering/shaders/remote-shader-compiler/running-the-remote-shader-compiler.md).

1. In a command line window, navigate to the `lumberyard_version\dev\` directory and locate the `lmbr_pak_shaders.sh` file.

1. Invoke `lmbr_pak_shaders.sh` with a command that passes the game project name and the platform.

```
   lmbr_pak_shaders.sh game_project_name METAL ios
```
**Example**

For the Samples Project shaders, run this command:

```
   lmbr_pak_shaders.sh SamplesProject METAL ios
```

### Deploying Shader .Pak Files

After the batch file finishes building your game project's shader `.pak` file, confirm that these files are present in the `lumberyard_version\dev\Build\ios\game_project_name\` directory:
+ `ShaderCache.pak` – Holds every compiled shader, drawn on only when a shader is absent from the current level's shader cache.
+ `ShaderCacheStartup.pak` – Holds a subset of compiled shaders that speed up the engine's startup.

**To pack assets for your app**

1. Navigate to the `lumberyard_version\dev\` directory.

1. Copy the `Build<game_project_name>_Paks_PC.bat` file and rename it to `Build<game_project_name>_Paks_iOS.bat`.

1. Use your preferred text editor to open the `Build<game_project_name>_Paks_iOS.bat` file.

1. Edit the file as follows:
   + Line 20: `.\%BINFOLDER%\AssetProcessorBatch.exe /gamefolder=game_project_name /platforms=ios`
   + Line 25: `.\%BINFOLDER%\rc\rc.exe /job=%BINFOLDER%\rc\RCJob_Generic_MakePaks.xml /p=ios /game=game_project_name`

1. Save the file.

1. Run the `Build<game_project_name>_Paks_iOS.bat` file and wait for the `.pak` files to finish building.

### Using Shader .Pak Files

Bring the shader .pak files into your Xcode project.

**To use shader .pak files**

1. Navigate to the `lumberyard_version\dev\Cache\game_project_name\ios_paks\` directory. The generated .pak files are saved here.

1. Do one of the following to add the .pak files to your Xcode project:
   + If your `Cache` directory is shared between your Windows and macOS computers, reopen your Xcode project. That adds the files to your `Resources` directory.
   + Copy the `ios_paks` directory into the `lumberyard_version\dev\Cache\game_project_name\` directory on your macOS computer. Then reopen your Xcode project.

### Configuring the App Store Settings

Each Lumberyard project ships with an `Info.plist` file holding default values for these settings:
+ Display name
+ App icon
+ Splash screen
+ Screen orientation
+ Other related settings

The `Info.plist` file lives in the `lumberyard_version\dev\Code\game_project_name\Resources\IOSLauncher\` directory. Default app icons and splash screens sit in the `Images.xcassets` directory. For guidance on using the default app icons and splash screens, see the [Lumberyard Logos and Branding Guidelines].

Make sure the `Info.plist` file is writeable, then edit these settings' values in Xcode. For how to change these settings in Xcode, see [Configuring Your Xcode Project for Distribution].


Prerequisites: [owning Creating a Release App context](preparing-your-code.md).
