# Lumberyard Performance Tuning Guidelines for Mobile Devices

<a id="source-using-android_modelsxml-and-ios_modelsxml-files"></a> <a id="source-gpu-memory-gmem"></a> <a id="source-setting-the-gmem-mode"></a>

To decide which mobile devices map to the low, medium, high, or very high configuration files, Lumberyard reads two `.xml` files. The `android_models.xml` and `ios_models.xml` files sit in the `/lumberyard_version/dev/Engine/Config/gpu` directory.

**Example android_models.xml file**
The Samsung Galaxy S5 entry shows that Lumberyard accepts regular expressions in a device model number. When a device model appears more than once, the last occurrence wins and binds to its configuration file.

```
<DeviceList>
    <Config file="android_low.cfg">
        <Device model="KFTHWI"/> 
        <Device model="Nexus 7"/> 
        <Device model="Nexus 5"/> 
        <Device model="SM-N910H"/> 
        <Device model="SM-G900\w{1,2}"/> 
   </Config>
    <Config file="android_medium.cfg">
        <Device model="SM-T217S"/> 
        <Device model="SM-N920C"/> 
    </Config>
    <Config file="android_high.cfg">
        <Device model="Nexus 6"/> 
        <Device model="Pixel"/> 
    </Config>
    <Config file="android_veryhigh.cfg">
    </Config>
</DeviceList>
```

### GPU Memory (GMEM)

GPU memory (GMEM) is a family of optimizations that taps the GPU's local memory to cut down on shuttling large textures across the CPU/GPU boundary. Which GMEM mode is available depends on the mobile device's capabilities:
+ 256 bit mode – While running the early Z pass, building the GBuffer, and deferring decals, rain, and snow passes, the engine can hold three GBuffer render targets plus depth or stencil in the GPU's local pixel memory. During the renderer's deferred shading passes, this mode likewise keeps the diffuse and specular light accumulation textures in that local GPU pixel memory.
+ 128 bit mode – During the renderer's deferred shading passes, this mode keeps the diffuse and specular light accumulation textures in the GPU's local pixel memory. It delivers a smaller performance gain than 256 bit mode. On the upside, 128 bit mode unlocks certain rendering features that 256 bit mode cannot use.
+ Disabled – In this state GMEM is either unsupported or has been switched off in the configuration files.

To detect which GMEM mode an Android device supports, the renderer checks two OpenGL extensions:
+ Framebuffer fetch (256 bit mode)
+ Pixel Local Storage (128 bit mode)

On the iOS devices Lumberyard supports, both GMEM 256 bit mode and 128 bit mode work.

### Setting the GMEM Mode

The `r_EnableGMEMPath` console variable turns GMEM on or off.
+ **0** = Switches GMEM off in the renderer.
+ **1** = Lets the renderer run GMEM in 256 bit mode. When the device lacks 256 bit support, the renderer falls back to 128 bit mode. When it lacks 128 bit support too, the renderer turns GMEM off.
+ **2** = Lets the renderer run GMEM in 128 bit mode.

GMEM can only be switched on or off as the engine starts up. Add the `r_EnableGMEMPath` console variable to one of these files:
+ `android_low.cfg`
+ `android_medium.cfg`
+ `android_high.cfg`
+ `android_veryhigh.cfg`
+ `ios_low.cfg`
+ `ios_medium.cfg`
+ `ios_high.cfg`
+ `ios_veryhigh.cfg`
+ `system_android_es3.cfg`
+ `system_ios_ios.cfg`

**Note**
To avoid visual artifacts and performance problems, never alter the `r_EnableGMEMPath` console variable while the game is running.


Prerequisites: [owning Lumberyard Performance Tuning Guidelines for Mobile Devices context](art-guidelines.md).
