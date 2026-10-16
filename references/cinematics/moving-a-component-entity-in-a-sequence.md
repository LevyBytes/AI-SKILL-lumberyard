# Moving a Component Entity in a Sequence: Moving a Component Entity in a Sequence

<a id="source-moving-a-component-entity-in-a-sequence"></a> <a id="source-moving-a-component-entity-in-a-sequence-1"></a>

A **Transform** component rides on every component entity. So the moment such an entity joins a sequence, its **Position** and **Rotation** tracks turn up on their own. You're free to work the **Position** and **Rotation** properties for that component entity inside a sequence. Toss in the **Scale** track as well if you want a handle on the component entity's overall size.

Each of these tracks holds an **XYZ** subtrack, letting you animate each axis on its own.

Drop in as many keys per track as the job needs, and shape the transitions with the ****Curve Editor****.

For more information, see [Using Animation Curves](using-animation-curves.md).

For moving component entities, the workflows below are what we suggest:
+ Position the component entity in the level, then lay down your animation keys by hand.

For more information, see [Adding and Removing Animation Keys on Tracks](adding-and-removing-animation-keys-on-tracks.md)
+ Lean on record mode to lay down your keys. For more information, see [Using Record Mode](using-record-mode.md).

**To set transform keys with record mode**

1. Inside the Track View, make or pick a sequence and add a component entity. See [Adding Component Entities](adding-component-entities.md).

1. By default, the entity's **Transform** component drops the **Position** and **Rotation** tracks into the sequence automatically.

1. To hold the game object's present position and rotation, drop an animation key on both tracks at `0` on the timeline.

1. Grab the playhead and drag it to another spot on the timeline.

1. Slide the Track View window aside or dock it so it stays open without blocking the viewport for the level you have open.

1. Click the **Start Animation Recording** icon to switch into record mode.

1. From the viewport or the **Entity Outliner**, pick the component entity.

1. Reach for the translation tool to push the entity deeper into the level. Entering values in the **Transform** component properties works too.

1. Glance at the sequence timeline. Fresh keys turn up on the **Position** track at the `1` second mark.

1. Slide the playhead to wherever the next animation key should sit, then adjust the property values once more.

1. Once you're done, click the **Start Animation Recording** icon again to leave record mode.
