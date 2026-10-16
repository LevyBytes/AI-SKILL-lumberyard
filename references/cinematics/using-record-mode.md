# Using Record Mode: Using Record Mode

<a id="source-using-record-mode"></a> <a id="source-using-record-mode-1"></a>

On the Track View's **Play** toolbar sits the **Start Animation Recording** icon, which switches on record mode. Under record mode you work component entities for a sequence right in the viewport, and animation keys drop onto the matching node tracks in the timeline at wherever the playhead currently sits.

**To use record mode**

1. Within the Track View, pick or make the sequence you want.

1. On the **Play** toolbar, click the **Start Animation Recording** icon.

1. In the viewport, work a component entity that belongs to your sequence. Your edits then turn up in the timeline as animation keys.

1. To halt recording, click the **Start Animation Recording** icon once more.

**Note**
For an animation to unfold over time, you have to march the playhead to different spots on the timeline. Leave it put and you'll just overwrite the keys at that one timeline spot as you work the component entities in the level.

There's also the **Start Auto Recording** option. Choose it and the playhead marches along the timeline on its own at the set interval. One second is the default, so the playhead jumps ahead every second. Dial that value down and the playhead writes keys more often — though that can leave you with a pile of keys to clean up once recording wraps.

**To start auto recording**

1. Within the Track View, pick or make the sequence you want.

1. On the **Play** toolbar, click the **Start Auto Recording** icon. The playhead then marches through the timeline on its own per the drop-down menu setting.

1. In the viewport, work a component entity that belongs to your sequence. As the playhead marches and you edit component entities, your edits show up in the timeline as animation keys.

1. To halt auto recording, click the **Start Auto Recording** icon once more.

**Example 1: Recording Component Entity Changes**
The example below uses the **Transform** component, but the same idea carries to any component tracks flagged as animation keys in the sequence. Under record mode you skip setting keys by hand each time you edit your component entities.

1. Within a level, a component entity belongs to a sequence.

1. By default, the component entity's **Transform** component already carries sequence tracks for the **Position** and **Rotation** properties.

1. To hold the game object's present position and rotation, set down a key on each track at the timeline's `0` position.

1. Grab the playhead and drag it elsewhere on the timeline. Here it moves to `1` second.

1. Slide the Track View window aside or dock it so it stays open without blocking the viewport for the level you have open.

1. Click the **Start Animation Recording** icon to switch into record mode.

1. From the viewport or the **Entity Outliner**, pick the component entity.

1. Reach for the **Transform** tool to push the entity deeper into the level. You can also enter different values in the **Transform** component properties.

1. Glance at the sequence timeline. Fresh keys turn up on the **Position** track at `1` second.

1. Slide the playhead to wherever the next animation key should sit, then adjust the property values once more.

1. Once you're done, click the **Start Animation Recording** icon again to leave record mode.

**Example 2: Recording Camera Movement from Camera View**
The example below shows how animation keys land in the sequence on their own as you position the camera within the level through the chosen camera's lens.

1. Within a level, a component entity carrying the **Camera** component belongs to your sequence.

1. By default, the component entity's **Transform** component holds sequence tracks for the **Position** and **Rotation** properties.

1. To hold the game object's present position and rotation, anchor a key on either track at the `0` point of the timeline.

1. Grab the playhead and move it elsewhere on the timeline.

1. Slide the Track View window aside or dock it so it stays open without blocking the viewport for the level you have open.

1. Click the **Start Animation Recording** icon to switch into record mode.

1. Over in the viewport window's left corner, right-click **Perspective**, choose **Camera**, then name the camera that belongs to your sequence. The label flips from **Perspective** to **Camera entity: *NameOfYourCamera***.

1. As long as you're looking through the camera's lens, moving around the level carries the camera with you, rotations included. Under record mode this lays down animation keys wherever the playhead currently sits.

1. Slide the playhead whenever you need another animation key in the timeline, then move the camera view around inside the level.

1. Once you're done, click the **Start Animation Recording** icon again to leave record mode.
