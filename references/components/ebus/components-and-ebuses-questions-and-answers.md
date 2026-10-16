# Components and EBuses

<a id="source-components-and-ebuses-questions-and-answers-creating-system-components-editor-components"></a> <a id="source-overview"></a> <a id="source-components-and-ebuses-questions-and-answers"></a> <a id="source-components-and-ebuses-questions-and-answers-1"></a>

What follows is a set of questions and answers about working with components and EBuses in Amazon Lumberyard.

**Q. Is it possible to mix Lumberyard's legacy object entity system with its newer component entity system? If so, what is the best practice?**
A. Turn on the legacy systems and the two can run alongside each other. That said, there is no formal machinery for making them cooperate the way most games would assume.

**Q. Are there combinations of components that should be avoided?**
A. As a rule, no. Bear in mind, though, that each component carries a modest resource cost. Where a simpler approach reaches the same goal, steer clear of stringing together long chains of components.

**Q. When should I make an editor component?**
A. Reach for one whenever you need editor-only behavior, or whenever the editor's data has to differ from the runtime's data. For more information, see [Editor Components](../../editor/component-mode/editor-components/sample-editor-component.md).

**Q. What is the best practice for a component to communicate with another component on the same entity? What if the component is on a different entity?**
A. Lean on EBuses for both raising events and watching for them. For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**Q. What is the best way to find component entities at runtime?**
A. Which technique fits depends on your situation. A few options are:
+ Adopt a convention where the [Tag](../tag.md) component stamps tags onto particular kinds of entities. You then locate the entities you are after by their tags. Keep in mind that sweeping every entity in a sprawling world can be costly.
+ Build a custom component that subscribes to a fresh EBus for some event. When the time is right, fire that event so every entity can respond to it as needed.
+ Where a hard connection is feasible, use a component that holds an entity reference. From there, look the entity up directly by its ID at runtime.

**Q. What is the best way to group component entities?**
A. Because the [Entity Outliner](../entity-outliner.md) in Lumberyard Editor lays entities out in a parent–child hierarchy, nest entities beneath a parent wherever you can. That gives you organization with context.

**Q. What are best practices for organizing and working with a large number of component entities in Lumberyard Editor?**
A. Lean on [slices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slices.md) for content that repeats, where it fits. Build a hierarchy of entities so that big groups are easy to collapse or hide in the Entity Outliner.

**Q. How should I decide whether to place code in a component constructor, in an `OnInit`, or in an `OnActivate` method?**
A. Apply these guidelines:
+ Constructor: Reserve it for base initialization. The constructor fires a single time, at the moment the class is created.
+ `OnInit`: Runs once only, after every component has been created. As with a constructor, keep an `OnInit` method to initialization code that is needed just once. In certain situations, however, `OnInit` suits late binding or late initialization better.
+ `OnActivate`: Reach for this function for anything that must be set up or initialized each time the entity activates. How often an entity activates varies with editor or game logic and with whatever actions take place. This routinely covers chores such as wiring up to EBuses so the entity hears about events. The matching disconnects belong in `DeActivate`.

**Q. What are best practices for adding or removing components at runtime?**
A. To add or strip a component at runtime, the owning entity has to be deactivated and then activated again. The operation is light on resources, but you have to keep state intact by stashing it before deactivation and putting it back after activation.

**Q. What are best practices for creating entities and adding components at runtime using C++?**
A. Runtime creation is supported by only a portion of Lumberyard's components. A custom component has to be written deliberately to allow runtime creation. For a discussion of the differences between editor and runtime components, see [Editor Components](../../editor/component-mode/editor-components/sample-editor-component.md).
