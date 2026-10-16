# ATL Controls: ATL Controls, ATL Default Controls

<a id="source-atl-controls"></a> <a id="source-atl-controls-1"></a> <a id="source-atl-default-controls"></a>

For its conversation with the audio middleware, the game leans on Audio Translation Layer (ATL) controls. Every ATL control points at some piece of data that was authored inside the middleware's own authoring tool. That layer of abstraction is what lets you reshuffle the mappings quickly, with no need to revise how the game integrates its controls.

For the complete roster of audio control types, see [ATL Controls Pane](atl-controls-pane.md).

### ATL Default Controls

Out of the box, the **Audio Controls Editor** spins up the ATL controls below on its own. You'll find them sitting in the `default_controls` folder.

Illustration: ATL controls that the Audio Controls Editor automatically creates by default. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md)).

**Default ATL Controls**

| Name | Description |
| --- | --- |
| do_nothing | A trigger serving as a blank event slot where `play`/`stop` trigger pairs can be dropped in. Set `do_nothing` on the `stop` trigger and the `play` trigger won't halt of its own accord. |
| get_focus | A trigger fired whenever the application window in Lumberyard Editor regains focus. |
| lose_focus | A trigger fired whenever the application window in Lumberyard Editor drops focus.  Want the `get_focus` and `lose_focus` triggers off? Use the console command `s_IgnoreWindowFocus` = `1`. That's handy while remote-connecting Wwise Profiler, keeping audio playing even as the Wwise Authoring Tool application holds focus. |
| mute_all | A trigger fired when you choose **Mute Audio**, found on the lower menu bar of Lumberyard Editor. |
| unmute_all | A trigger fired when you choose **Mute Audio**, found on the lower menu bar of Lumberyard Editor. |
| object_speed | An RTPC control updated to track the speed of its associated entity in the level. Per-entity speed calculation is something you switch on through the `object_velocity_tracking` control. |
| object_velocity_tracking | A switch for turning the per-entity calculation of `object_speed` on or off. Wiring this switch to the audio middleware isn't necessary, since the data it carries is Lumberyard-specific. |
| ObstructionOcclusionCalculationType | A switch that selects an entity's obstruction-and-occlusion calculation method. The switch state values it offers are `Ignore`, `SingleRay`, and `MultiRay`. Wiring this switch to the audio middleware isn't necessary, since the data it carries is Lumberyard-specific. |
