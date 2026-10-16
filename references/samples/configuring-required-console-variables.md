# Configuring Required Console Variables: Configuring Required Console Variables, Optional Console Variables, Known Issue

<a id="source-configuring-required-console-variables"></a> <a id="source-configuring-required-console-variables-1"></a> <a id="source-optional-console-variables"></a> <a id="source-known-issue"></a>

Console variables – Console variables (CVARs) are a kind of variable you can tweak through Lumberyard's console interface. For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

The console variable below has to be set so your project can support the head-mounted display.

**output_to_hmd = 1**
Turns on output to the head-mounted display (HMD) and lets users toggle stereoscopic output mid-game. With it on, the connected headset's height and width resolution are detected and applied automatically.

Set the console variables below to 0 to switch them off. These features are either pointless for virtual reality or too heavy for a virtual reality environment.

**r_DepthOfField = 0**
Turns off the depth of field setting. 0 = disabled; 1 = enabled; 2 = hdr time of day enabled.

**r_MotionBlur = 0**
Turns off the motion blur setting. 0 = no motion blur; 1 = camera and object motion blur; 2 = debug mode.

**r_ResolutionScale**
A float value. Scales the resolution to gain performance. For instance, **0.5** halves the resolution in both width and height while keeping the aspect ratio.

**e_gi = 0**
Turns off the global illumination setting. 0 = disabled; 1 = enabled.

### Optional Console Variables

The console variables below are optional yet strongly advised. Switching off the rendering features that follow yields better performance in a virtual reality environment. Should you need any rendering feature that these example variables explicitly disable, you can re-enable it, though performance will suffer.

**sys_spec = 2**
Sets the system configuration spec to medium. 0 = custom; 1 = low; 2 = medium; 3 = high; 4 = very high.

**r_ssdoHalfRes = 3**
Applies [screen space directional occlusion (SSDO)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#ssdo) bandwidth optimizations to half-resolution output. 0 = full resolution; 1 = lower resolution; 2 = low res depth (except for small camera field of views) to avoid artifacts; 3 = half resolution output.

**r_Refraction = 0**
Turns off refraction. 0 = disabled; 1 = enabled.

**r_CBufferUseNativeDepth = 0**
Stops the depth buffer from being used as the coverage buffer. 0 = disabled; 1 = enabled.

**r_DeferredShadingTiled = 0**
Turns off tiled shading. 0 = disabled; 1 = tiled forward shading for transparent objects; 2 = tiled deferred and forward shading; 3 = tiled deferred and forward shading with debug info; 4 = light coverage visualization.

**r_SSReflections = 0**
Turns off glossy screen space reflections. 0 = disabled; 1 = enabled.

### Known Issue

The VR system has a known issue: leaving the console variable `e_CheckOcclusion` set to `1` (its default) can make the Entity geometry flicker now and then.

The `e_CheckOcclusion` console variable runs a visible check inside the check occlusion job.

To head off the flicker, the VR sample levels now ship with `e_CheckOcclusion = 0`, and we suggest setting this console variable to `0` in your other projects too.
