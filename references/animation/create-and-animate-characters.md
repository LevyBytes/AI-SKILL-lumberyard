# Create and animate characters: Create and animate characters

<a id="source-create-and-animate-characters"></a> <a id="source-create-and-animate-characters-1"></a>

Nearly every game project needs an animated character moving through the environment. That might be a character under player control, or one driven by AI that engages with the level around it.

In Amazon Lumberyard, the **EMotion FX Animation Editor** is your tool for animating characters. Building a character means binding one or more skinned models onto an animation skeleton (authored within a digital content creation tool such as Maya). From there you import the character into the **Animation Editor** and assign the animations you want it to carry.

You can then blend animations so your character flows from one animation into the next, and set the conditions under which an animation plays for a character. You might, for example, have your character start out idle. After a few seconds, the character begins to walk, then run, then slow back down until it returns to idle.

Within the **Animation Editor**, you get to preview your characters' animations and the blends between them.

Lumberyard ships the **FBX Settings** tool, which takes static `.fbx` content — meshes, skeletons, skins, animations, and materials — and converts it into Lumberyard assets. For more information, see [Customize FBX asset export with FBX Settings](../assets/fbx/customize-fbx-asset-export-with-fbx-settings.md).

**Note**
On Lumberyard 1.10 or earlier, the legacy animation system (Geppetto and Mannequin) is available for these tasks. For more information, see Animation System in the *Amazon Lumberyard Legacy Reference*.

**Topics**
+ [Animation Editor Concepts and Terms](animation-editor-concepts-and-terms/about-animation-graphs.md)
+ [Animation Editor User Interface](animation-editor-user-interface.md)
+ [Animation Editor File Types](animation-editor-file-types.md)
+ [Getting Started with the Animation Editor](getting-started-with-the-animation-editor/creating-a-motion-set.md)
+ [Referencing External Anim Graphs](referencing-external-anim-graphs/benefits.md)
+ [Synchronizing Animation Graphs: Example](synchronizing-animation-graphs-example/add-required-components.md)
+ [Animation Editor Components](animation-editor-components.md)
+ [Using Morph Targets to Deform Characters](using-morph-targets-to-deform-characters/prerequisites.md)
+ [Customizing State Machine Routing with Sparse Motion Sets](customizing-state-machine-routing-with-sparse-motion-sets.md)
+ [Animation Editor Nodes](animation-editor-nodes.md)
+ [Using Tags with Animation Graphs](using-tags-with-animation-graphs.md)
+ [Customizing EMotion FX Objects](customizing-emotion-fx-objects.md)
+ [Creating Custom Motion Events and Parameters Using C++](creating-custom-motion-events-and-parameters-using-c.md)
+ [Creating and Simulating a PhysX Ragdoll](../physics/creating-and-simulating-a-phys-x-ragdoll/setting-up-a-ragdoll.md)
+ [Creating Additive Animations](creating-additive-animations.md)
+ [Retargeting Motions](retargeting-motions.md)
+ [Creating Simulated Objects](creating-simulated-objects.md)
+ [Add Cloth Colliders to actors](../physics/cloth/add-cloth-colliders-to-actors.md)
+ [Best Practices for Working with Skinned Meshes for Animation](best-practices-for-working-with-skinned-meshes-for-animation.md)
