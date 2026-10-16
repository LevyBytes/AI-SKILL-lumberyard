# Adding Components to an Entity: Adding Components to an Entity

<a id="source-adding-components-to-an-entity"></a> <a id="source-adding-components-to-an-entity-1"></a>

Once an entity exists, you're free to add components onto it.

**To add a component to an entity**

1. In the **Entity Inspector**, click **Add Component**, or right-click and choose **Add Component**.

1. Components fall into categories like **Animation**, **Camera**, and **Gameplay**. To track down a particular component fast, type its name into the search bar at the top of the component list.
**Note**
Hover over a component name to see a description of it.

1. Select the component.

1. Specify your settings for the component.

1. When you add a component that depends on another to work, the **Entity Inspector** shows the following message.

As an example, the **Ragdoll** component additionally needs the **Skinned Mesh** component. Click **Add Required Component** and pick the component it needs.
**Note**
A component must have its required dependencies present to show up in game mode. The **Entity Inspector** raises a warning in these cases:
Incompatibilities exist between components
A component is missing a required component
A component is a duplicate
You have to clear up the problem before the component can be used on the entity. If you don't, the component stays disabled.
