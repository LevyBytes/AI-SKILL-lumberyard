# Positioning a Camera

<a id="source-positioning-a-camera"></a> <a id="source-positioning-a-camera-1"></a> <a id="source-animating-the-camera"></a> <a id="source-blending-cameras"></a> <a id="source-blending-from-game-camera-to-sequence-camera"></a> <a id="source-blending-cameras-within-a-sequence"></a>

A camera's position and rotation are yours to steer, setting its facing direction throughout a sequence. Animate either over time to make the camera dynamic. Where several cameras are in play, you also decide whether they snap over at once or ease from one to the next.

### Animating the Camera

The suggested approach is to switch into record mode and then animate the camera while looking through that particular camera's lens. For more information, see [Using Record Mode](using-record-mode.md).

**Note**
The component entity camera can still be nudged around the level from the default editor camera. That route, though, makes it harder to tell which way the camera is pointing.

**Example**

1. Within a level, a component entity carries a **Camera** component. That component entity belongs to your sequence.

1. By default, the entity's **Transform** component supplies the **Position** and **Rotation** tracks in the sequence.

1. To lock in the game object's present position and rotation, place an animation key at the timeline's `0` mark on each of the two tracks.

1. Grab the playhead and drag it elsewhere along the timeline.

1. Slide the Track View window aside or dock it so it stays open without covering the viewport for the level you have open

1. Click the **Start Animation Recording** icon to switch into record mode.

1. Over in the viewport window's left corner, right-click **Perspective**, choose **Camera**, and then name the camera that belongs to your sequence. The label flips from **Perspective** to **Camera entity: *NameOfYourCamera***.

1. As long as you're looking through the camera's lens, moving around the level carries the camera along with you, rotations included. Under record mode this lays down animation keys wherever the playhead currently sits.

1. Shift the playhead whenever you want another animation key in the timeline, then move the camera view around inside the level.

1. Once you're done, click the **Start Animation Recording** icon again to leave record mode.

### Blending Cameras

By default, swapping between cameras happens instantly. For a softer hand-off, though, you can blend the cameras into one another. Blend a camera into and out of the camera-controlled sequence, or blend among the cameras that make up the sequence.

### Blending from Game Camera to Sequence Camera

**To use the default game camera**

1. Beneath the **Director** node, on the **Camera** track, drop an animation key onto the timeline.

1. Double-click that animation key and confirm the **Camera** property reads **None**.

1. Place a second key on the **Camera** track's timeline. It can sit at the start of the sequence, the end, or both.

1. Double-click the animation key sitting before a camera change and, for **Blend time**, give a value in seconds. That value sets how the current camera eases into the next.
**Note**
Doing this builds a blend running the game camera into the sequence one, or carrying the sequence camera back out to the game camera, according to where you drop the key and tune the **Blend time**.

### Blending Cameras within a Sequence

A blended camera key carries the current camera's position, rotation, and field of view across into the next camera on the **Camera** track. That lets the cut play as one continuous camera move rather than a hard jump cut.

**To create a blended camera key**

1. Pick the key for the first camera in the blend.

1. Double-click the key and do the following:

1. For **Camera**, pick the camera you want to begin with.

1. For **Blend time**, give a value above `0`. This is the span, in seconds, over which the blend plays out.
**Example**

When the first camera comes in as a track view node, you then have to add at least one animation key to the **Position**, **Rotation**, and **Field of View** tracks while using blended sequence cameras.

Here, the **Camera** track opens at `0` seconds on **CinematicsCamera** and blends into **Camera5** by `2` seconds.
