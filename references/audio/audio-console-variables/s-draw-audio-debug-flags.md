# Audio Console Variables: Audio Console Variables, s_DrawAudioDebug flags, s_ExecuteTrigger, file cache, obstruction and position controls

<a id="source-audio-console-variables"></a> <a id="source-audio-console-variables-1"></a>

The console variables listed here are the ones you can use with the Lumberyard Audio system.

**s_ATLPoolSize**
Gives, in KB, the size of the memory pool the audio translation layer (ATL) draws on.
Default values: PC = 8192, Mac = 8192, Linux = 8192, iOS = 8192, Android = 4096

**s_AudioEventPoolSize**
Fixes how many audio events get preallocated.
Default values: PC = 512, Mac = 512, iOS = 128, Android = 128

**s_AudioLoggingOptions**
Switches the logging of audio-related messages on or off.
Default values: 0 (disabled), a = Errors, b = Warnings, c = Comments

**s_AudioObjectsDebugFilter**
Lets you narrow the displayed audio objects down to those matching a search string.
Default value: "" (all)

**s_AudioObjectPoolSize**
Fixes how many audio objects, plus their matching audio proxies, get preallocated.
Default values: PC = 2048, Mac = 2048, iOS = 256, Android = 256

**s_AudioProxiesInitType**
Acts as a global override. Once set, it dictates whether AudioProxies come up synchronously or asynchronously. Think of it as a performance lever, since bringing AudioProxies up asynchronously leans far less on the calling thread. The trade-off: pick asynchronous and audio playback arrives with a delay.
Values: 0 = AudioProxy-specific initialization; 1 = Initialize synchronously; 2 = Initialize asynchronously.
Default value: 0 (all platforms)

**s_AudioTriggersDebugFilter**
Lets you narrow the displayed audio triggers down to those matching a search string.
Default value: "" (all)

**s_DrawAudioDebug**
Paints AudioTranslationLayer-related debug data onto the screen.
Values:
+ 0: No audio debug info on the screen
+ a: Draw spheres around active audio objects
+ b: Show text labels for active audio objects
+ c: Show trigger names for active audio objects
+ d: Show current states for active audio objects
+ e: Show RTPC values for active audio objects
+ f: Show Environment amounts for active audio objects
+ g: Draw occlusion rays
+ h: Show occlusion ray labels
+ i: Draw sphere around active audio listener
+ v: List active Events
+ w: List active Audio Objects
+ x: Show FileCache Manager debug info
+ y: Show memory pool usage info for the audio impl

**s_ExecuteTrigger**
Runs an Audio Trigger. Name the audio trigger to run in the first argument; the second, optional, is an audio object ID. Supply that second argument and the trigger fires on the audio object carrying that ID; leave it out and it fires on the global audio object.

**s_FileCacheManagerDebugFilter**
Lets you narrow the display to particular AFCM entry kinds, namely Globals, Level Specifics, and Volatiles.
Values: Default = 0 (all); a = Globals; b = Level Specifics; c = Volatiles

**s_FileCacheManagerSize**
Gives, in KB, how much heap memory the AFCM sets aside.
Default values: PC = 393216, Mac = 393216, Linux = 393216, iOS = 2048, Android = 73728

**s_FullObstructionMaxDistance**
Past this distance from the listener, a sound's obstruction value begins tapering off with range.
Default value: 5 m

**s_IgnoreWindowFocus**
Set it to 1 and the sound system keeps playing even once the Editor or Game window drops focus.
Default value: 0 (off)

**s_OcclusionMaxDistance**
Any sound farther from the listener than this skips obstruction/occlusion calculation. Drop the value to 0 to turn those calculations off entirely.
Default value: 500 m

**s_OcclusionMaxSyncDistance**
Sounds closer to the listener than this run their physics rays synchronously; everything beyond runs asynchronously, a possible performance gain.
Default value: 10 m

**s_PositionUpdateThreshold**
An audio object stays silent toward the audio system on position until it has moved at least this far.
Default: 0.1 (10 cm)
