# Anim Graph Net Sync: Anim Graph Net Sync

<a id="source-anim-graph-net-sync"></a> <a id="source-anim-graph-net-sync-1"></a>

The [AnimGraph](anim-graph.md) component, which gives a character an animation graph and a motion set, won't sync its parameters over the network on its own. Lumberyard's [GridMate networking system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-intro.md) gives a server an authoritative means of replicating those parameters. That replication makes a character's movements on the server show up identically on every client connected to it.

To set up the replication, use Lumberyard's **Anim Graph Net Sync** component, which ships with the [EMotion FX Animation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-emotionfx-animation.md) gem. The **Anim Graph Net Sync** component depends on the [Network Binding](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-network-binding.md) component and can be added to any entity carrying the **AnimGraph** component.

For more information, see [Synchronizing Animations Across a Network](../../networking/synchronizing-animations-across-a-network/adding-animation-synchronization-to-an-entity.md).
