# ATL Controls Pane: ATL Controls Pane

<a id="source-atl-controls-pane"></a> <a id="source-atl-controls-pane-1"></a>

A range of control types lives in the **ATL Control** pane, and the icon next to each one flags its kind. The control's name is yours to customize.

**Audio Controls**

| Audio Control Type | Icon | Description |
| --- | --- | --- |
| Trigger | [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md) | Containers wired to events over in the audio middleware. The events you author can carry out actions like starting or stopping sounds, muting or unmuting buses, and so forth. To audition a trigger, right-click it and pick **Execute Trigger**, or simply hit the spacebar. |
| RTPC | [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md) | The game logic keeps refreshing a Real-Time Parameter Control (RTPC), a floating-point value, as time goes on. Each RTPC connects to a middleware parameter that drives and modulates the qualities of a sound. |
| Switch | [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md) | A variable the game logic can put into any one of several defined states, called switch states. For instance, a SurfaceType switch might carry the values Rock, Sand, or Grass. |
| Environment | [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md) | Set environments on audio objects to govern how much environmental effect, such as reverb or echo, gets applied. |
| Preload | [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md) | Preloads link to sound banks, the audio files that bundle packaged audio data. Inside that data you find both the signal content and its metadata. |

**To display a limited subset of control types**

1. Within the **Audio Controls Editor**, choose **Filters**.

1. Tick or untick the control types you want.
Illustration: Select or clear the control types. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md)).

**To add a new control**

1. Choose **Add**.

1. Pick which control type you'd like to add.
Illustration: Select the type of control you want to add. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-atl-editor-atl-controls.md)).
