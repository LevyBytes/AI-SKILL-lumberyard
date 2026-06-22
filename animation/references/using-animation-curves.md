# Using Animation Curves, Track View Editor Toolbars, Radial Blur Node, Component Entities And Component Nodes ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Animation Curves; Track View Editor Toolbars; Radial Blur Node; Component Entities and Component Nodes; Console Variable Node; Director \(Scene\) Node; Event Node; Material Node; Screen Fader Node; Using Record Mode.

## Using Animation Curves

### Using Animation Curves

The **Curve Editor** renders animations as function curves. Every track's curves trace how one property value animates — anchor, offset, color, or any property on a UI element.

**To open the **Curve Editor****

1. Do one of the following:
   + In the Track View, choose **View**, **Curve Editor**.
   + In the **View** toolbar, choose the **Curve Editor** icon ![[Curve editor button]].

1. Pick a keyframe on the timeline to bring it up in the **Curve Editor**.

**Note**
If you'd rather reach both tools at once, the Track View and **Curve Editor** can stay open together.

A curve breaks down into these three parts:

1. Curve or spline.

1. Keys on the curve/spline.

1. Tangent handles for the keys.

**To edit elements in a curve**

1. Pick a key to bring up its tangent handles, then drag the boxes on the keys or the tips of the tangent handles — unify tangents and automatic tangents included — to reshape them.

1. As you move keyframes, hold **Shift** to lock the motion to time alone.

1. Hold **Alt** to scale the chosen keyframes around the playhead's position.

The curve's path shows how the value travels between keyframes. Should the value run straight from one keyframe to the next (linear), the transitions between keyframes lose their smoothness. The default curve eases the value smoothly in and out. An in tangent plus an out tangent belong to each key. Whichever effect you're chasing, the toolbar icons flip the tangents to auto, zero, step, or linear, and you can also drag the tangent handles by hand.

Out of the box, animation tracks record with a smooth transition. To reshape a curve's behavior to either side of your chosen key, work the buttons along the top of the **Curve Editor** toolbar; spline keys can also be dragged to a new spot on the timeline.

Below are some tips for working in the **Curve Editor**:
+ Scroll the mouse wheel to push the zoom in or pull it out
+ Hold and drag the middle mouse wheel to pan around
+ Drag a box across several spline keys to grab them at once
+

**To adjust a spline key**

1. Within the **Node Pane**, pick a track. That track's curves come up in the **Curve Editor**.

1. Within the **Curve Editor**, pick a spline key.

1. Do one of the following:
     + Drag the spline key to a different point on the timeline.
     + Use the toolbar buttons to select a preset: auto, zero, step, or linear.
+

**To edit multiple elements at once**

1. Within the **Node** browser, pick the parent track or sub-track.

1. Drag the spline key to a different point on the timeline.

1. Use the toolbar buttons to select a preset: auto, zero, step, or linear.

## Track View Editor Toolbars

### Track View Editor Toolbars

The Track View's principal sections are laid out below:

1. **Main toolbar** – Tools for building and reworking sequences and the tracks within them. Folded into the main toolbar are the **Sequence/Node**, **View**, **Play**, **Keys**, and **Tracks** toolbars. To show or hide toolbars, right-click the main toolbar and tick your choices.

1. **Node browser** – A tree pane listing every node and the tracks tied to it. Nodes either point at existing component entities or are ones you add to a sequence, such as a **Director** Node.

1. **Track Editor** – A track timeline holding every node track flagged for animation keys. Each timeline row lines up with a track shown in the node browser.

1. **Key properties** – A pane surfacing more detail on the selected animation key. It also reports the key's number on the track and its timeline position in seconds. Color (RGB) values and floats are the usual properties.

1. ****Curve Editor**** – A pane for steering keys and their interpolation across all sequence nodes. The ****Curve Editor**** hands you finer control over easing curves in or out, making certain curves linear, and the like, to suit your animation needs.

For more information, see [Using Animation Curves](cinematics-track-view-editor-animation-curves.md).

**Note**
Hovering over a button in the Track View brings up its description.

## Radial Blur Node

### Radial Blur Node

The **Radial Blur** node blurs the animation outward in a radial pattern from a chosen center point.

**To add a Radial Blur node in the Track View**

1. Within the Track View, right-click either the sequence (top node) or the **Director** node in the tree as appropriate, then choose **Add Radial Blur Node**.

1. For each key in the list that follows, click the matching key found beneath the **RadialBlur** node.

1. Double-click to drop the key onto its highlighted timeline row.

1.  Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

**Radial Blur Node Key Properties**

| Property | Description |
| --- | --- |
| Amount | How strong the blur effect is. Range is 0 to 1. |
| ScreenPosX | Where the effect's center sits on the X axis. The range runs -1 to 1, with 0.5 marking the screen's center. |
| ScreenPosY | Where the effect's center sits on the Y axis. Range runs -1 to 1, with 0.5 marking the screen's center. |
| Blurring Radius | How large the blur effect is. The range goes from 0 (not visible) to 1 (covers the entire screen). |

## Component Entities and Component Nodes

### Component Entities and Component Nodes

**Topics**
+ [Naming and Identifying Component Entities](#cinematics-track-view-component-entity-name-components)
+ [Adding or Removing Components from a Component Entity](#cinematics-track-view-component-entity-add-remove-components)
+ [Animating Components on a Component Entity](#cinematics-track-view-animating-components-on-component-entities)

Inside the Track View, *component entity nodes* act as containers that hold *component nodes*.

When you animate something through the Track View, the animation track lands on a component node. Component entity nodes hold no tracks or key properties of their own.

**Example**
The component entity **GameObject** holds **Transform**, **Mesh**, and **Point Light** components. Add the **GameObject** component entity to a Track View sequence and all those components appear in the node browser. The component entity node simply references which components the sequence animates.

Component nodes that support animation nest as children beneath their entity node, and you can attach animation tracks to any of them.

**To add a track to an animation node**

1. Within the Track View, make or pick a sequence.

1. From the node browser, right-click and choose **Add Track**, then pick the component property.

Not every component is animatable in the Track View. For instance, the **Visibility** track is available only for the **Mesh** component. The **Point Light** component, by contrast, offers several tracks you can fold into the sequence. In the example below, the **Color**, **DiffuseMultiplier**, and **Visible** tracks join the sequence.

For more on bringing node support into the Track View, see [Exposing Custom Components to Track View for Animation](component-entity-system-track-view.md).

### Naming and Identifying Component Entities

Lumberyard tags component entities by entity ID, which frees you to name them however you please — reusing one name across several entities included. Within the Track View, when component entity nodes carry matching names, a number gets tacked onto the name. That leaves the component entity's name in the level untouched, though it can make picking out which entity to animate trickier.

**Example**

Where component entities share a name — say, several instances of one slice — you can still tell which entity you're editing. For more information, see [Working with Slices and Sequences](working-with-slices-cinematic-sequences.md).

### Adding or Removing Components from a Component Entity

Add a component to a component entity in Lumberyard Editor and it shows up automatically on any of that entity's nodes in the Track View. Remove a component and both it and any of its animation data drop out of the Track View as well.

**Important**
Take care pulling components off component entities, since it can ripple through your existing sequence. Strip a **Simple Motion** component from an entity that's part of a sequence, for example, and the animation loses its reference to the specified animation.

### Animating Components on a Component Entity

Component nodes that support animation nest as children beneath their associated component entity node, and you can attach animation tracks to any of them.

**To add an animation track to a component node**

1. Within the Track View, pick or make a sequence.

1. From the node browser, right-click the component node and choose **Add Track**, then pick the track you want.

**Note**
Certain components allow only a handful of tracks to be animated in a sequence. For component-specific properties, see the [Component Reference](component-components.md).
Not every component is animatable in the Track View. For more on bringing node support into the Track View, see [Exposing Custom Components to Track View for Animation](component-entity-system-track-view.md).

Once the component entity nodes are in the sequence and the tracks to animate are set, you can begin adding keyframes to the timeline. At each keyframe you mark the timeline spot where the property animates and edit its properties.

For more information, see [Adding and Removing Animation Keys on Tracks](adding-removing-animation-keys-on-tracks.md).

## Console Variable Node

### Console Variable Node

The **Console Variable** node lets you bring console variables into a track view sequence and animate them.

**To add a console variable node in Track View**

1. Within the Track View, right-click either the sequence (top node) or the **Director** node in the tree as appropriate, then click **Add Console Variable**. Give it a name and click **OK**.

1. Down at the bottom of **Lumberyard Editor**, right-click the text box in the **Console** window to bring up the **Console Variables** window, which lists every console variable on hand.

1. Hover over the console variable you want for a tool tip describing it along with its valid values.

1. Within the Track View, pick the **value** key found beneath the console variable node.

1. To place a key, double-click the spot you want on its highlighted timeline row. Double-click the green marker, then beneath **Key Properties** type a value into **Value**.

**To animate a console variable**

1. Within the Track View, click **View**, **Curve Editor**.

1. Click the **Set In Tangent To Step** button — third from the left above the timeline window — to lock in the console variable's keyframes.

## Director \(Scene\) Node

### Director (Scene) Node

The **Director (Scene)** node carries a camera track that names the live camera for a track view sequence. Beneath the **Director** node you can place sequence-specific nodes — **Depth of Field** or **Comment**, for instance — that override the matching nodes set at the sequence level.

**To add a Director node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, click the **Add Sequence** ![[Image NOT FOUND]] icon.

1. In the **Add New Sequence** dialog box, type a name for your sequence and click **OK**.

1. Right-click your sequence and choose **Add Director (Scene) Node**.

1. Right-click the **Director** node and click **Add Track**.

1. Pick the track and double-click to drop the key onto its highlighted timeline row.

1. Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

The tracks below can be added to the **Director** node, after which you set their key properties.
**Director Node Tracks and Key Properties**
[[See the AWS documentation website for more details]]

**Note**
Several **Director** nodes can live in one scene, yet only a single **Director** node is live at a time.
To switch the live **Director** node, right-click the node and choose **Set as Active Director**. Deactivating a **Director** node shuts off every child node animation under it. That's handy when you want to flip animation on and off for particular objects inside the same track view sequence.

## Event Node

### Event Node

Drop an **Event** node into your sequence to fire triggers and pass values along to Script Canvas. **Track Events** are built in the **Track View Events** window. You then bind a **Track Event** to an animation key placed on the **Event** node's track. Playing that key during the sequence fires the event, and Script Canvas leans on the **Track Event** to kick off more script logic.

**To add an Event node**

1. Within the Track View, pick or make a sequence.

1. From the node browser, right-click and choose **Add Event Node**.

1. In the **Track Event Name** window, type a name for the track and choose **OK**.

Doing so builds a **Track Event** node, and a **Track Event** track is attached to that node automatically.

**To create a Track Event**

1. From the node browser, right-click and choose **Edit Events**. The **Track View Events** window opens.

1. Within the **Track View Events** window, click **Add** to make an event.

1. Type an event name and choose **OK**. Your track event then shows up in the window.

1. When you're done, close the window. That track event is now yours to reference in Script Canvas.

## Material Node

### Material Node

**Material** nodes let you animate the everyday material properties you'd usually adjust in the **Material Editor**. You can bring **Material** nodes in by way of a sequence or from the **Director** node.

**Note**
A **Material** node's name has to be the full path of the material you mean to animate, exactly as it reads in the **Material Editor**.

It works well to first pick the material you want to animate inside the **Material Editor**.

**To add a Material node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Material Editor**.

1. Browse to the material you intend to animate.

1. Right-click the selected material and choose **Copy Path to Clipboard**. Where the material sits in a material group, pick the group and copy its name to the clipboard.

1. Choose **Tools**, **Track View**.

1. Make or pick an existing sequence or **Director** node to hold the animation.

1. From the node tree, right-click and choose **Add Material Node**, then in the **Material Name** dialog box press **Ctrl+V** to paste the full material path you copied back in step 3, and click **OK**.

1. Where the material lives in a material group, the text turns red on the **Material** node in the Track View. That signals no submaterial has been picked yet.

To bring in a submaterial, do the following:

1. Within the Track View, right-click the **Material** node.

1. Pick the submaterial you mean to animate.

1. The **Material** node text should stop showing red.

1. To attach tracks to the **Material** node, right-click the node name and choose **Add Track**. The table below lists the tracks on offer.

**Material Node Tracks**

| Track | Key Property | Description |
| --- | --- | --- |
| Diffuse | Color (RGB) | RGB values that set a material's base color. |
| Emissive Color | Color (RGB) | RGB values letting objects throw off light and stay visible in the dark. |
| Emissive Intensity | Float (0.00 to 1.0) | A float steering the brightness, faking light cast off the surface so an object glows. |
| Emittance Map Gamma | Float (1.0 to 2.0) | A float stretching the emittance map's lower range, which dims the darker colors. |
| Glossiness | Float (0 to 255) | How sharp or acute the specular reflection reads. Values of `10` or under scatter the reflection; values above `10` tighten it. |
| Indirect Color | Color (RBG) | RGB values that tint the bounce light coming from global illumination. |
| Opacity | Float (0.00 to 1.0) | The level of transparency. Values under `50` lean toward the white end of the alpha channel map; values over `50` lean toward the black end. |
| SSSIndex | Float (0.00 to 3.99) | Governs the subsurface scattering profile and its amount.  For marble, give a value from `0.01` to `0.99`.  For skin, give a value from `1.00` to `1.99`. |
| Specular | Color (RGB) | A material's reflective brightness and color when light strikes the object — the higher the value, the shinier it reads.  For reflections in shades of black and white, give R, G, and B the same value; for colored reflections, give each a different one. |

## Screen Fader Node

### Screen Fader Node

The **Screen Fader** node lets you fade a scene's screen in and out.

**To add a Screen Fader node in the Track View**

1. Within the Track View, right-click the sequence (top node) or the **Director** node in the tree as appropriate, then choose **Add Screen Fader**.

1. Click the **Fader** key beneath the **ScreenFader** node.

1. Double-click to drop the key onto its highlighted timeline row.

1. Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

**Screen Fader Node Key Properties**

| Property | Description |
| --- | --- |
| Type | Picks either FadeIn or FadeOut values. |
| ChangeType | For this transition type, one of the following can be specified:  [[See the AWS documentation website for more details]] |
| Color | Picks the RGB value the fade uses. |
| Duration | Picks how long the screen takes to fade in or out. |
| Texture | Picks a texture file to lay over the screen as an overlay. An alpha texture often serves effects such as dirt or blood. The texture multiplies against the color value, letting you animate the brightness across the fade. |
| Use Current Color | Skips the Color property and takes the color from the previous key instead. |

## Using Record Mode

### Using Record Mode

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
