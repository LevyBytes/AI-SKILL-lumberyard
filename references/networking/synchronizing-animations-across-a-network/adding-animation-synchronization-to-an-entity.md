# Synchronizing Animations Across a Network

<a id="source-synchronizing-animations-across-a-network-synchronizing-game-state-using-components-nvidia-blast-visual-debugger-simulate-destruction-with-nvidia-blast-"></a> <a id="source-overview"></a> <a id="source-synchronizing-animations-across-a-network"></a> <a id="source-synchronizing-animations-across-a-network-1"></a> <a id="source-adding-animation-synchronization-to-an-entity"></a>

Adding an animation graph plus a motion set to a character is what the **[AnimGraph](../../animation/components/anim-graph.md)** component is for. Synchronizing that **AnimGraph** component's parameters — its EMotion FX animation state — across the network calls for these two components:
+ **[Network Binding](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-network-binding.md)**
+ **[Anim Graph Net Sync](../../animation/components/anim-graph-net-sync.md)**

Shipping inside the [**EMotion FX Animation**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-emotionfx-animation.md) gem, the **Anim Graph Net Sync** component depends on the **Network Binding** component. Any entity carrying the **Anim Graph** component can take an **Anim Graph Net Sync** component as well.

**Topics**
+ [Adding Animation Synchronization to an Entity](adding-animation-synchronization-to-an-entity.md)
+ [Running the Samples Project in a Server and Client Configuration](animation-sync-server-and-client-sample.md)

### Adding Animation Synchronization to an Entity

Walk through the steps below to attach the **Network Binding** and **Anim Graph Net Sync** components to the Rin character found in the [Advanced_RinLocomotion Sample](../../animation/advanced-rin-locomotion-sample.md) level of the [Samples Project](../../samples/samples-project.md).

**To add animation synchronization to an entity**

1. Inside the **Project Configurator**, carry out the following:

1. Using the steps under [Choosing a Game Project to Open](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md#project-configurator-launch-projects), make **SamplesProject** your default project.

1. Using the steps under [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md), turn on the **Multiplayer** gem for the Samples Project.

1. Shut down the **Project Configurator**, and then [launch Lumberyard Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-intro.md).

1. Within Lumberyard Editor, pick **File**, **Open Level**, or hit **Ctrl+O**.

1. From the **Open a Level** dialog box, under **Levels**, **Samples**, pick **Advanced_RinLocomotion**, then click **Open**.

1. Pick **Tools**, **Entity Inspector**.

1. Within the viewport, zoom in on the Rin character and select it.

1. Confirm that **Rin** shows up in the **Name** field of the **Entity Inspector**.

1. Type **anim** into the **Entity Inspector** search box.

Rin's **AnimGraph** component carries four parameters:
   + `movement_speed`
   + `movement_direction`
   + `attacking`
   + `jumping`

After you attach the **Network Binding** and **Anim Graph Net Sync** components, changes to these parameters replicate out to the other network peers.

1. From the **Entity Inspector**, pick **Add Component**.

1. Type **Network** into the **Entity Inspector** search box.

1. Pick **Network Binding**.

1. Within the **Entity Inspector**, click **Add Component**.

1. Type **anim** into the **Entity Inspector** search box.

1. Pick **Anim Graph Net Sync**.

The **Anim Graph Net Sync** component is now attached to the **Rin** entity.

Out of the box, the **Anim Graph Net Sync** component keeps only the animation parameters in sync. If you want more precision — at the cost of additional network bandwidth — you can also opt to synchronize **active nodes** and **motion nodes**.

1. Pick **File**, **Save** or hit **Ctrl+S** to save the level.
