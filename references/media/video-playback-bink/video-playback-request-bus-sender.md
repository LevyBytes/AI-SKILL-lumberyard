# Video Playback Bink

<a id="source-videoplaybackrequestbussender"></a> <a id="source-videoplaybacknotificationbushandler"></a> <a id="source-videoplaybackrequestbussender-object"></a> <a id="source-videoplaybacknotificationbushandler-object"></a>

**Parameters**
`EntityID`

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](video-playback-request-bus-sender.md) for more.

#### VideoPlaybackNotificationBusHandler

Surfaces callbacks into your Lua script that fire on events that occur while the video plays.

See [VideoPlaybackNotificationBusHandler Object](video-playback-request-bus-sender.md) for more.

**Parameters**
`Table` – The Lua table you want the callback functions exposed on. Pass `self` to expose them to the current Lua script.
`EntityId` –

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](video-playback-request-bus-sender.md) for more.

### VideoPlaybackRequestBusSender Object

The `VideoPlaybackRequestBusSender` object holds functions you use to issue requests to the video playback component.

`Bool IsPlaying()`
Yields `true` for as long as the video is running. A paused or stopped video yields `false`.

`Void Play()`
Plays the video. With nothing selected, or playback already in progress, this accomplishes nothing.

`Void Pause()`
Pauses the video. There's no effect when it is already paused.

`Void Stop()`
Brings the video to a halt and keeps the last frame on screen. A subsequent play begins again from frame one. If it's already halted, nothing changes; from playing or paused, it halts.

`Void EnableLooping(Bool)`
Decides if the video loops around to its beginning by itself after the end is reached. Provide `true` to enable looping and `false` to disable it. Looping defaults to disabled.

`Void SetPlaybackSpeed(Float)`
Decides how quickly the video runs. By way of example: **1.0** plays normally, **0.5** at half pace, **2.0** at twice, and so on.
Exercise care choosing the speed. Too high a value can render playback choppy.

### VideoPlaybackNotificationBusHandler Object

The `VideoPlaybackNotificationBusHandler` object surfaces callback functions to your Lua script that fire on events happening during video playback.

`Void OnPlaybackStarted()`
Triggered as video playback commences.

`Void OnPlaybackPaused()`
Triggered upon a pause in video playback. A stop does not set it off.

`Void OnPlaybackStopped()`
Triggered when a user halts video playback. If the clip plays through to the end without looping enabled, it stays untriggered.

`Void OnPlaybackFinished()`
Invoked once every frame of the video has played. It isn't invoked when the user manually stops playback. With looping enabled, it fires each time the video loops.

Prerequisites: [owning Video Playback Bink context](prerequisites.md).
