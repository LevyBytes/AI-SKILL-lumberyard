# Using Morph Targets to Deform Characters: Previewing Morph Targets on Actors, Creating Motion Nodes with Morph Targets

<a id="source-previewing-morph-targets-on-actors"></a> <a id="source-creating-motion-nodes-with-morph-targets"></a>

Ahead of time, you can take a look at an actor's morph targets.

**To preview morph targets**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, pick **View**, **Morph Targets**.

1. Within the **Morph Targets** window, take a look at morph target shapes on your actor by running through the following:

1. Select the **Select All** check box.

When this is on, the morph target sliders take priority over the morph target motions playing on your actor.

1. Slide the controls beside the morph target name to watch the actor's mesh deform.

1. Click **Edit** beside the morph target to tune the slider's range as needed. The default range runs `0` to `1`.

1. After the preview, uncheck the **Select All** box and shut the **Morph Targets** window.

### Creating Motion Nodes with Morph Targets

Building a motion node with morph targets runs much like the other ways of generating a motion node.

**To create a motion node with morph targets**

1. Within the **Animation Editor**, on the **Motion Sets** tab, under **Motion Set Management**, do one of the following:
   + Click the **+** icon to create a motion set.
   + Click the folder icon to open the **Pick EMotion FX Motion Set** window and pick a motion set to import. Click **OK**.

1. In the **Anim Graphs** pane, click the **+** icon to make an animation graph.

1. Drag the **Motion** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. In the animation graph, pick the **Motion** node you added.

1. Over in the **Attributes** pane, click **Select motions**.

1. Within the **Motion Selection** window, pick the motion holding the morph targets you want imported, then click **OK**.


Prerequisites: [owning Using Morph Targets to Deform Characters context](prerequisites.md).
