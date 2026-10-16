# Packaging Your Assets: Packaging Your Assets

<a id="source-packaging-your-assets"></a> <a id="source-packaging-your-assets-1"></a>

Your assets have to sit inside your Lumberyard game project's root directory before they can go into a new gem, because that's how the Lumberyard Asset Pipeline imports them and turns them into assets the engine can use. Having moved and imported them, test the assets in Lumberyard to confirm they still behave as expected. Only then do you relocate the verified assets into the gem directory structure that was set up when you created the gem.

**Tip**
A namespace-style workflow or acronyms when naming the asset directories inside gems is recommended, since it heads off clashes with assets that share a name.
For instance, slipping an extra directory in between `Assets` and `Textures` keeps your textures from colliding with another gem's identically named ones. The layout might end up like this:
`lumberyard_version\dev\Gems\gem_name\Assets\example_name\Textures\CommonTextureName.tif`

**To package your assets**

1. Set up your asset directory.

1. Make a directory directly under your game project's root. The **Samples Project**, for example, has its game project root at `\dev\SamplesProject`.

1. Drop your assets into that new directory, together with any related files and subfolders holding files the assets depend on, such as textures. Preserve the original folder structure inside the asset directory so relative paths in your assets don't break.

1. If you'd like, add extra subdirectories for organization. Just fix up any file references the reshuffle might break.

1. Bring the assets into Lumberyard by launching it. The Asset Processor spots the new assets on its own and imports them.

1. Verify and test the assets.

1. In Lumberyard, open a level and locate your asset directory in the **Asset Browser**. Should the **Asset Browser** be closed, click **Tools**, **Asset Browser** to open it.

1. Drag the assets into the level and confirm they look and behave correctly. Make any needed fixes, such as assigning textures or swapping materials.

1. Save whatever changes you made to the assets, then close Lumberyard.

1. Move the contents of the asset root directory you set up in Step 1 — including the metadata files the Asset Processor generated — into the new gem's `Assets` directory, found at `\dev\Gems\gem_name\Assets`.
**Note**
The Gem's `Assets` directory maps to the root of your project folder. For example, if your asset is in `\dev\project_name\my_asset\`, then it maps to the gem at `\dev\Gems\my_gem\Assets\my_asset\`.
