# Simple Motion: Simple Motion, Simple Motion Component Properties

<a id="source-simple-motion"></a> <a id="source-simple-motion-1"></a> <a id="source-simple-motion-component-properties"></a>

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Simple Motion** component lets you run a motion without involving an animation graph. Attach it to the **[Actor](actor.md)** component when a single motion is all your actor needs. When the motion is more involved, turn to the **[AnimGraph](anim-graph.md)** component instead.

To build cinematics around the **Simple Motion** component, see [Creating Character Animations with the Simple Motion Component](../creating-character-animations-with-the-simple-motion-component/overview.md).

### Simple Motion Component Properties

Illustration: Add the Simple Motion component to an entity to assign a motion for the actor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-simple-motion.md)).

****

| Property | Description |
| --- | --- |
| **Preview in Editor** | Plays the motion right inside Lumberyard Editor. |
| Motion | Picks the motion you want the actor to perform. |
| Loop motion | Keeps the animation playing without stopping. |
| Retarget motion | Lets a motion authored on an actor with one set of bone lengths play on a different actor whose bone lengths differ. With it on, the motion leaves bone lengths untouched. For it to work, the skeleton has to use the same hierarchy and identical bone names. |
| Reverse motion | Plays the animation backward. |
| Mirror motion | Flips the animation across the character's body parts. For instance, if the actor kicks with the right leg while planting the left, mirroring makes the left leg kick while the right stays planted. |
| Play speed | Sets how fast the motion plays back. |
| **Blend in time** | Sets the motion's blend-in time in seconds. Use it for a motion you want to begin while it blends out of a previous one. |
| **Blend out time** | Sets the motion's blend-out time in seconds. Use it for a motion that is playing now and will blend into the next one. |
