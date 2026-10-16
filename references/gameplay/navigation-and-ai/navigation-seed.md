# Navigation Seed: Navigation Seed

<a id="source-navigation-seed"></a> <a id="source-navigation-seed-1"></a>

The **Navigation Seed** component flags the portions of the [**Navigation Area**](navigation-area/component-properties.md) that AI agents can reach. Developers lean on it as a visual cue for figuring out where AI agents are able to travel.

A **[Navigation Area](navigation-area/component-properties.md)** component can wind up producing a busy-looking mesh dotted with disconnected islands. When that happens, pinning down exactly where your AI can go gets tricky. For those cases, drop in the **Navigation Seed** component to draw a color-coded map. Blue portions are reachable by AI; red portions are not.

Illustration: Example Navigation Seed component with red and blue chunks. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-seed.md)).

As an example, [static objects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-static-entities), [exclusion areas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-exclusion), or terrain features may split a [navigation area](navigation-area/component-properties.md) into several portions. The **Navigation Seed** component paints blue the places AI can reach once they're already in that portion (say, if they spawned there). When several navigation areas overlap in one spot, perhaps for different [agent types](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-navigation.md#component-navigation-properties), use the **Navigation Seed** component to compute reachability for every [agent type](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-properties-agent-types) or for one specific agent type in the portion where you dropped the navigation seed.

**To use the Navigation Seed component**

1. [Create a navigation area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md).

1. Split that navigation area into several portions with [static objects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-static-entities), [exclusion areas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#component-nav-area-exclusion), or terrain.

1. [Add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) the **Navigation Seed** component onto the navigation area entity or onto a separate entity.

1. To pin down an [agent type](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-navigation.md#component-navigation-properties), select it inside the **Navigation Seed** component.

1. [Move](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode) the seed about.

If you've [turned on visualization](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md#render-navigation-mesh), every AI-reachable area renders blue in the portion holding the navigation seed. Unreachable areas render red.

**To calculate accessibility for agent types**
+ Within the **Navigation Seed** component, take one of the following actions:

1. For reachability across all agent types, leave the **Agent Type** field empty.

1. For reachability of one specific agent type, choose a type from the **Agent Type** drop-down list.

The navigation seed visualization system stays off by default. You'll need the console to switch a few flags on.

**To enable Navigation Seed visualization**
+ Turn on the console variables below by setting each value to `1`.
  + `ai_MNMDebugAccessibility` (In Lumberyard Editor, you can also choose **Game**, **AI**, **Visualize Navigation Accessibility**./)
  + `ai_DebugDraw`
  + `ai_DebugDrawNavigation`

See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for more.

**Note**
The **Navigation Seed **component lives only inside Lumberyard Editor.
