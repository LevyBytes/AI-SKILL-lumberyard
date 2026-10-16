# Build and bundle assets for release in Lumberyard: Run your packaged release, Next Steps

<a id="source-run-your-packaged-release"></a> <a id="source-next-steps"></a>

1. Open a command prompt and move to your packaged release at `%USERPROFILE%\StarterGameRelease`.

1. Run your game's launcher executable and bring up the map:

```
   release\StarterGameLauncher.exe +map singleplayer
```

Provided your content bundles are right, the starter game loads and is playable. Hit **Alt+F4** to quit the game.

Seeing objects render but textures missing usually signals that you forgot to export the level before packaging the assets, or that you left the `level.pak` file out of the seeds. Some shaders could also be absent — travel the level again and rebuild the shader package.

When the test fails, a handful of familiar problems can show up. You might see error messages, watch the launcher shut down, or land on a black screen. For deeper troubleshooting help, see [Resolving Missing Assets](../../pipeline/resolving-missing-assets/missing-product-dependencies.md) and [Compiling Shaders for Release Builds](../compiling-shaders-for-release-builds.md).

**Note**
Running the release build spins up a `User` subdirectory beneath your release build directory. Be sure to delete that directory before you ship the release build.

### Next Steps

With the basics of bundling assets for release behind you, here's where to read next:
+ Find out how bundles get mounted so you can stream content in dynamically. See [Creating Multiple Asset Bundles](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-multiple-bundles.md).
+ Explore what the asset bundler can do. See [Lumberyard Asset Bundler Command-Line Tool Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md).
+ Learn how to scan for missing dependencies inside your bundles. See [Using the Missing Dependency Scanner](../../pipeline/using-the-missing-dependency-scanner/taking-action.md)
+ For Asset Bundler questions and support, see [the Amazon Lumberyard forums].


Prerequisites: [owning Build and bundle assets for release in Lumberyard context](prerequisites.md).
