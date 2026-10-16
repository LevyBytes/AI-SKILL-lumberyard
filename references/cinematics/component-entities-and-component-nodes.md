# Component Entities and Component Nodes

<a id="source-component-entities-and-component-nodes"></a> <a id="source-component-entities-and-component-nodes-1"></a> <a id="source-naming-and-identifying-component-entities"></a> <a id="source-adding-or-removing-components-from-a-component-entity"></a> <a id="source-animating-components-on-a-component-entity"></a>

**Topics**
+ [Naming and Identifying Component Entities](component-entities-and-component-nodes.md)
+ [Adding or Removing Components from a Component Entity](component-entities-and-component-nodes.md)
+ [Animating Components on a Component Entity](component-entities-and-component-nodes.md)

Inside the Track View, *component entity nodes* act as containers that hold *component nodes*.

When you animate something through the Track View, the animation track lands on a component node. Component entity nodes hold no tracks or key properties of their own.

**Example**
The component entity **GameObject** holds **Transform**, **Mesh**, and **Point Light** components. Add the **GameObject** component entity to a Track View sequence and all those components appear in the node browser. The component entity node simply references which components the sequence animates.

Component nodes that support animation nest as children beneath their entity node, and you can attach animation tracks to any of them.

**To add a track to an animation node**

1. Within the Track View, make or pick a sequence.

1. From the node browser, right-click and choose **Add Track**, then pick the component property.

Not every component is animatable in the Track View. For instance, the **Visibility** track is available only for the **Mesh** component. The **Point Light** component, by contrast, offers several tracks you can fold into the sequence. In the example below, the **Color**, **DiffuseMultiplier**, and **Visible** tracks join the sequence.

For more on bringing node support into the Track View, see [Exposing Custom Components to Track View for Animation](../components/exposing-custom-components-to-track-view-for-animation/exposing-a-custom-component-example.md).

### Naming and Identifying Component Entities

Lumberyard tags component entities by entity ID, which frees you to name them however you please — reusing one name across several entities included. Within the Track View, when component entity nodes carry matching names, a number gets tacked onto the name. That leaves the component entity's name in the level untouched, though it can make picking out which entity to animate trickier.

**Example**

Where component entities share a name — say, several instances of one slice — you can still tell which entity you're editing. For more information, see [Working with Slices and Sequences](working-with-slices-and-sequences.md).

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
Certain components allow only a handful of tracks to be animated in a sequence. For component-specific properties, see the [Component Reference](../components/component-reference/ai.md).
Not every component is animatable in the Track View. For more on bringing node support into the Track View, see [Exposing Custom Components to Track View for Animation](../components/exposing-custom-components-to-track-view-for-animation/exposing-a-custom-component-example.md).

Once the component entity nodes are in the sequence and the tracks to animate are set, you can begin adding keyframes to the timeline. At each keyframe you mark the timeline spot where the property animates and edit its properties.

For more information, see [Adding and Removing Animation Keys on Tracks](adding-and-removing-animation-keys-on-tracks.md).
