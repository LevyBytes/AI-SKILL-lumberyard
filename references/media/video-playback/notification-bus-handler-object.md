# Video Playback: VideoPlaybackNotificationBusHandler Object

<a id="source-videoplaybacknotificationbushandler-object"></a>

The `VideoPlaybackNotificationBusHandler` object surfaces callback functions to your Lua script that fire on events happening during video playback.

`Void OnPlaybackStarted()`
Fires the moment video playback gets under way.

`Void OnPlaybackPaused()`
Fires when video playback is paused. A video stop does not trigger it.

`Void OnPlaybackStopped()`
Fires when a user halts video playback. Should the video reach its end with looping off, this one won't fire.

`Void OnPlaybackFinished()`
Fires once all of the video's frames have run. A manual stop by the user won't trigger it. Where looping is on, it fires on each loop of the video.
