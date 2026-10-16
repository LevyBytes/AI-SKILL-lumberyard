# Video Playback

<a id="source-setting-up-stereo-video-playback"></a> <a id="source-lua-bindings-for-video-playback"></a> <a id="source-global-functions"></a> <a id="source-videoplaybackrequestbussender"></a> <a id="source-videoplaybacknotificationbushandler"></a> <a id="source-videoplaybackrequestbussender-object"></a>

Make sure you've finished the setup in [Setting Up Video Playback](prerequisites.md) before you start setting up stereo video playback.

With stereo video playback, the video shows each eye a slightly different image, which gives a 3D sense. Here *stereo* describes visual stereo only; the video playback component does not handle audio. Although audio isn't supported and has to be synchronized from outside, spatialized audio can still be played back. That requires the full, commercial Wwise build together with a 3D spatializer plugin like Oculus Spatializer or RealSpace 3D.

For stereo video playback, the source video file itself has to be authored for stereo. A top-bottom or bottom-top layout is what Lumberyard accepts. Confirming the video actually plays in stereo requires a VR headset.

To set up stereo video playback, walk through [Using the Video Playback Component](installing-lib-av.md). Only these parts of the setup differ:
+ You must use a source video file with 3D or stereo information
+ Begin with the **Stereo Layout** property at **Auto-Detect**. Should auto-detection fail, set it by hand to **Top-Bottom** or **Bottom-Top**.

Every supported video file is expected to carry its stereo layout in metadata. That said, it isn't mandatory and your encoder might not have added it. To inject stereo metadata into your video, see .

On entering game mode (with **Ctrl G**), the left eye of your video should appear. If it doesn't, adjust your **Stereo layout** setting.

Confirming stereo playback means entering VR mode. Click **VR Preview** in the lower right corner of the viewport to enter it. Then hit **Ctrl G** for game mode. If the **VR Preview** button is disabled, or VR preview won't start, check that your VR headset runs outside Lumberyard and then relaunch the Lumberyard editor.

Stereo video costs a lot of resources. Since the video usually sits near the player, flaws and artifacts in it are easy to spot. Counter that by using higher resolution videos where you can. To stay within your resource budget, avoid running more than one or two high resolution stereo videos simultaneously.

### Lua Bindings for Video Playback

Lua bindings let you talk to video playback components you've dropped into your scene through code. Lua gives you a means to build elaborate logic around playing, pausing, and stopping videos.

### Global Functions

These functions expose programming interfaces into the video playback systems.

#### VideoPlaybackRequestBusSender

**Parameters**
`EntityID`

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](setting-up-stereo-video-playback.md) for more.

#### VideoPlaybackNotificationBusHandler

Surfaces callbacks into your Lua script that fire on events that occur while the video plays.

See [VideoPlaybackNotificationBusHandler Object](notification-bus-handler-object.md) for more.

**Parameters**
`Table` – The Lua table you want the callback functions exposed on. Pass `self` to expose them to the current Lua script.
`EntityId` –

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](setting-up-stereo-video-playback.md) for more.

### VideoPlaybackRequestBusSender Object

The `VideoPlaybackRequestBusSender` object holds functions you use to issue requests to the video playback component.

`Bool IsPlaying()`
While the video runs, returns `true`. Returns `false` whenever it's paused or stopped.

`Void Play()`
Plays the video. Where no video has been chosen, or one is mid-playback, the call has no effect.

`Void Pause()`
Pauses the video. Calling this on an already-paused video does nothing.

`Void Stop()`
Halts the video and stays on its final frame. On the next play it restarts at frame one. An already-stopped video is left as-is; a playing or paused one comes to a stop.

`Void EnableLooping(Bool)`
Governs whether, on hitting the end, the video automatically loops back to its start. Send `true` to switch looping on, `false` to switch it off. Looping starts off by default.

`Void SetPlaybackSpeed(Float)`
Governs the rate at which the video plays. As examples: **1.0** runs at normal pace, **0.5** at half, **2.0** at double, and onward.
Treat the speed value with care. Setting it too high can leave playback choppy.
