# VideoPlaybackRequestBus: VideoPlaybackRequestBus, Play, Pause, Stop, EnableLooping, IsPlaying, SetPlaybackSpeed

<a id="source-videoplaybackrequestbus"></a> <a id="source-play"></a> <a id="source-pause"></a> <a id="source-stop"></a> <a id="source-enablelooping"></a> <a id="source-isplaying"></a> <a id="source-setplaybackspeed"></a>

Exposes the video playback services for use.

### Play

Begins or resumes a movie attached to the current entity.

**Syntax**

```
void Play()
```

### Pause

Holds a movie attached to the current entity.

**Syntax**

```
void Pause()
```

### Stop

Halts a movie attached to the current entity.

**Syntax**

```
void Stop()
```

### EnableLooping

Chooses whether the movie attached to the current entity repeats.

**Syntax**

```
void EnableLooping(bool enable)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| enable | bool | Pass true to repeat; false to play once. |

### IsPlaying

Reports whether the video is playing at the moment

**Syntax**

```
bool IsPlaying()
```

**Returns:** `true` when the video is playing right now; `false` when it is paused or halted.

**Return Type:** `bool`

**Default Return:** `false`

### SetPlaybackSpeed

Adjusts playback speed by a multiple of the present speed.

**Syntax**

```
void SetPlaybackSpeed(float speedFactor)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| speedFactor | float | The factor applied to the playback speed. As examples, pass 0.5f for half speed or 2.0f for double speed. |
