# Navigation Area: Navigation Area, Navigation Area Component Properties, Navigating Around Static Objects

<a id="source-navigation-area"></a> <a id="source-navigation-area-1"></a> <a id="source-navigation-area-component-properties"></a> <a id="source-navigating-around-static-objects"></a>

For the AI System's benefit, the **Navigation Area** component lays out the characteristics of a navigable area or volume. Pair it with the **[Polygon Prism Shape](../../../components/shapes-and-splines/polygon-prism-shape/component-properties.md)** component, which establishes the volume that the navigation area occupies.

**Note**
Adding a **Navigation Area** component also requires that you add the **Polygon Prism Shape** component.

To learn how to tune the **Polygon Prism Shape** component, see [Polygon Prism Shape](../../../components/shapes-and-splines/polygon-prism-shape/component-properties.md).

Once a **Navigation Area** exists, every spot reachable by the chosen AI [**Agent Type**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-properties) appears blue when you [render the navigation mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#render-navigation-mesh). Spots that can't be traversed, like deep pits and steep slopes, come up blank. Exclusion areas and the zones around static objects render blank too. And even where static objects, terrain features, and exclusion areas carve your navigation area into separate pieces, each traversable piece still renders blue.

Illustration: Navigation Area ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

For finer control over AI accessibility, you can bring in a **[Navigation Seed](../navigation-seed.md)** component.

**To add a Navigation Area**

1. Inside the Viewport, close to the spot where the navigation area should go, right-click and pick **Create entity**.

1. With that fresh entity selected in the **Entity Outliner**, [add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) the **Navigation Area** component onto it.
Illustration: Navigation Area component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

1. Within the **Navigation Area** component, beside **Agent Types**, click **+**.

Beside **[0]**, choose **MediumSizedCharacters**. This property sets which [types of agents](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-properties) are able to navigate the area.

1. Add the **Polygon Prism** component. [Adjust the size and shape](../../../components/shapes-and-splines/polygon-prism-shape/working-with-polygon-prism-components.md) of the **Polygon Prism**. Make sure your terrain and objects pass through the polygon prism's volume. [Adjust the height](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md#component-polygon-prism-height-adjustment) where needed.

Should the polygon prism float over your terrain without fully cutting into it, the navigation system won't generate the right traversable areas. In the examples that follow, one navigation area sits too far above the terrain (1) while another is placed correctly on it (2). When the navigation area is too high, use the [move](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode) tool to drop the entity's Z (up and down) position.
Illustration: Enable Show Navigation Areas and View Agent Type in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

**To view the generated Navigation Area mesh**

1. From Lumberyard Editor, pick **Game**, **AI**, **Show Navigation Areas**.

1. From Lumberyard Editor, pick **Game**, **AI**, **View Agent Type**, then switch on whichever agent type you'd like to display.

1. From Lumberyard Editor, pick **Game**, **AI**, **Continuous Update** so the navigation mesh reflects your edits as you reshape the terrain or area.
Illustration: Enable Show Navigation Areas, View Agent Type, and Continuous Update in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

In a navigation mesh, the traversable regions show up blue.

**Topics**
+ [Navigation Area Component Properties](component-properties.md)
+ [Navigating Around Static Objects](component-properties.md)
+ [Creating Navigation Mesh Exclusion Areas](creating-navigation-mesh-exclusion-areas.md)
+ [Navigation Physics Integration](creating-navigation-mesh-exclusion-areas.md)
+ [NavigationAreaRequestBus EBus Interface](creating-navigation-mesh-exclusion-areas.md)

### Navigation Area Component Properties

These are the properties exposed by the **Navigation Area** component:

**Agent Types**
Sets which AI types are allowed to cross this navigation area. The agent types come from `lumberyard_version\dev\your_project_name\Scripts\AI\Navigation.xml`. Click the **+** icon to list more than one agent type for this area.
This property is how you limit which agents may move through the area. For example, you might let characters travel a narrow corridor while keeping vehicles out.
To assign an agent type to your AI, refer to the [Navigation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-navigation.md) component.

**Exclusion**
Selecting this turns the navigation area subtractive, cutting a hole out of an existing navigation mesh. See [Creating Navigation Mesh Exclusion Areas](creating-navigation-mesh-exclusion-areas.md) for more.

### Navigating Around Static Objects

As Lumberyard generates the navigation mesh, it's able to automatically leave out regions that shouldn't be walkable, such as a large boulder or a tree trunk. For the navigation system to detect those regions properly, you have to mark their **Transform** component as static.

**To mark an entity as static**

1. From the **Entity Outliner**, pick the entity. It could be a tree, boulder, building, or anything else you'd rather the AI not walk through.

1. On the **[Transform](../../../components/transform/component-properties.md)** component, enable the **Static** property.

The example below shows how the navigation mesh looks around a boulder while the **Static** property is unselected.

Illustration: Navigation mesh goes through the boulder because Static is not selected on the boulder's Transform component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).

This next example is the same navigation mesh, only now the boulder's **Static** property is selected.

Illustration: Navigation mesh creates an exclusion area around the boulder, because Static is selected on the boulder's Transform component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)).
