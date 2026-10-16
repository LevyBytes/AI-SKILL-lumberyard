# Adding Component Entities: Adding Component Entities

<a id="source-adding-component-entities"></a> <a id="source-adding-component-entities-1"></a>

Within the Track View, what a sequence animates depends on what you place into it. If, for example, you mean to animate an entity carrying an **Actor** or **Light** component, drop that component entity into a sequence and then tweak its properties.

**To add a component entity to a sequence**

1. From the viewport or the **Entity Outliner**, pick the entity.

1. Inside the Track View, pick or create whichever sequence you intend to use.

1. Do one of the following:
   + In the node browser, right-click and choose **Add Selected Entity**.
   + On the **Sequence/Node** toolbar, click the **Add Selected Entity** icon.

Every component entity carries the **Transform** component. Because of that, the **Position** and **Rotation** properties are animatable on each component entity belonging to the sequence, however you need them.

Should the entity carry other components, those too may turn up in the sequence. Note, though, that a handful of components can't be animated within the Track View.

For the ones that are available, a right-click reveals the extra tracks you can bring into the sequence. A few component properties cannot become a track in a sequence and so cannot be animated.

To learn more, see [Component Entities and Component Nodes](component-entities-and-component-nodes.md).

The topics below cover working with the usual component entities inside a sequence.

**Topics**
+ [Adding Lighting](adding-lighting.md)
+ [Adding a Camera](adding-a-camera.md)
