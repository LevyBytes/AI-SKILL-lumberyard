# Working with Slices and Sequences

<a id="source-working-with-slices-and-sequences"></a> <a id="source-working-with-slices-and-sequences-1"></a> <a id="source-avoid-external-references"></a> <a id="source-determine-which-instantiated-slice-is-in-the-active-track-view-sequence"></a> <a id="source-avoid-animating-the-parent-entity-in-a-slice"></a> <a id="source-avoid-setting-a-directors-camera-track-in-a-sequence-in-a-slice"></a>

Building a track view sequence that contains entities held in slices, or adding a track view sequence inside a slice, follows the very same process as creating one in a level. The workflow doesn't change. That said, review the best practices below for working with slices and track view sequences.

For more about slices, see [Working with Slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md).

### Avoid External References

Like any reference inside a slice, an external reference made from within the slice will break once you also instantiate that slice in a different level.

Say you have a track view sequence inside a slice that also animates an entity outside the slice. Instantiate that slice in another level and the track view sequence can no longer locate the external animated entity. That entity's animation then applies to no entity at all.

To sidestep the problem, any entity driven by a slice's track view sequence should live in that same slice or in one of its child slices.

### Determine Which Instantiated Slice is in the Active Track View Sequence

Instantiating a slice that contains a track view sequence produces yet another track view sequence carrying the same name as the original slice.

**Example : Determine which sequence is active**

1. You create a track view sequence named *Seq* that is in a slice and you then instantiate that slice three times in the level.

1. In the Track View, the **Active Sequence** drop-down menu now lists *Seq* three times, once per instantiated slice. Since the slices share a name, it's not obvious which instance of the sequence you're editing in the Track View.

1. To work out which slice you're editing, go to the Track View, open the **Node Browser**, right-click the track view sequence, and from the context menu choose **Select in Viewport**.

1. In the **Entity Outliner**, you can see the selected slice instance and track view sequence that you are editing.

### Avoid Animating the Parent Entity in a Slice

When you instantiate a slice for a track view sequence, make sure parent entities go unanimated. Child entities can be animated, but a parent entity cannot be animated inside a slice.

**Example : Animate Child Entities in a Slice**
The **Entity Outliner** displays two **Parent** slices, each holding two child entities and a track view sequence.

In the Track View, the **ExampleSequence** animates only the slice's two child entities. The **Parent** entity can't be animated within a slice.

**Note**
The **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component animates in local space relative to its parent. Move a slice's root transform once it's instantiated and all the child entity animations inside move along with it. Instantiate the slice and relocate it, and the animations play back at that new spot.

### Avoid Setting a Director's Camera Track in a Sequence in a Slice

Assume that several slices could be instantiated and replaying the slice sequence simultaneously. That means a **Director** node setting the camera track in a sequence might be running at different local movie times at once. The order in which slice animations play can also shift from tick to tick. As a best practice, steer clear of the **Camera** track within **Director** nodes for sequences inside slices.

For more information, see [Director (Scene) Node](director-scene-node.md).
