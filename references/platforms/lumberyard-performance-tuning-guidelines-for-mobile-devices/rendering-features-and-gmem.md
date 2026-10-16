# Lumberyard Performance Tuning Guidelines for Mobile Devices

<a id="source-rendering-features-and-gmem"></a> <a id="source-memory-and-app-size"></a> <a id="source-particle-rendering-features-and-performance"></a>

GMEM lets you tune both the mode and the rendering features to hit the right visual quality and performance across a spread of mobile devices. Beefier devices might run GMEM 128 bit mode and still clear your performance targets. Use your device's configuration files together with the `android_models.xml` or `ios_models.xml` files to define your requirements.

Turning on GMEM 256 bit mode rules out these features:
+ Motion blur
+ Temporal antialiasing
+ Screen space reflections
+ Screen space directional occlusion
+ Fur
+ Deferred subsurface scattering
+ Volumetric fog
+ Deferred rain or snow occlusion

Turning on GMEM 128 bit mode rules out these features:
+ Fur
+ Deferred subsurface scattering
+ Volumetric fog
+ Deferred rain or snow occlusion

When you want a rendering feature that GMEM 128 bit mode supports but 256 bit mode does not, the renderer drops the mode to 128 automatically — even when the configuration files request 256.

Disable GMEM to make every rendering feature available.

### Memory and App Size

Since memory is scarce on mobile hardware, take steps to shrink both your app's footprint and its memory demands. Follow these guidelines:
+ Ship only the resources your game actually uses.
  + Turn on just the gems your game needs. That keeps stray code and assets out of your app bundle.
+ Ship only the assets your game actually uses.
  + Inspect your game project's `Cache` directory to see which assets the build will pack into the app bundle.
  + On Windows, run WinDirStat to spot the heaviest assets and decide whether to bundle them or host them online as a separate download.
  + Strip out editor-only assets that Asset Processor places in the `Cache` directory. That shrinks the final app bundle.
  + Strip out assets from the engine directory. Even assets your game never touches can bloat the final bundle considerably. The `defaulttextures.xml` file lists textures some game projects won't use; you'll find it in the `/lumberyard_version/dev/Engine/EngineAssets` directory.
+ Steer clear of static allocations. Doing so trims your executable's size and makes runtime memory management safer.
+ Offer downloads for region-specific assets. When your app carries localized content and you intend to ship to several regions, think about splitting the app up and hosting each region's data on Amazon S3. The dynamic content system can then fetch region-specific assets.

**Android**
To cut down a bulky app, reach for the tools bundled with the Android NDK to inspect your executable — objdump or nm, for example. The nm tool can disassemble your binaries and report the size of each code segment. It can also enumerate symbols and reveal whether code got linked into your binary unexpectedly.

### Particle Rendering Features and Performance

Particles look to sun and light volumes to figure out how the scene lights them. Since light volumes are pricey on mobile, we advise against using the feature on medium- and low-end devices. Control how particles are lit through the `e_LightVolumes` console variable, using these values:
+ `0` = Neither the sun nor light volume lights affect particles.
+ `1` = Both the sun and light volume lights affect particles.
+ `2` = Only the sun light affects particles.

Prerequisites: [owning Lumberyard Performance Tuning Guidelines for Mobile Devices context](art-guidelines.md).
