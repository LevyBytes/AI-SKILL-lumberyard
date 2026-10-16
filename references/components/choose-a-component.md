# Step 1 Choose A Component: Step 1 Choose A Component, Step 1: Choose a Component, [ Before ], [ After ]

<a id="source-step-1-choose-a-component"></a> <a id="source-step-1-choose-a-component-1"></a> <a id="source--before-"></a> <a id="source--after-"></a>

Start by picking the component you'll attach a Component Mode to. Strong picks are components whose data lives out in the 3D world — shape, light, and physics among them — since you watch each edit register straight in the viewport. Less suitable are components such as **Audio** and **Script Canvas**, whose properties offer nothing to manipulate in the viewport.

The **[Point Light](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-point-light.md)** component carries this walkthrough, chosen because its behaviour is easy to picture. By the time you finish, editing the **Point Light** component happens in the viewport rather than through typed-in values in the **Entity Inspector**.

**Note**
Component Mode only applies while you're editing — it's an edit-time feature. [Editor Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-editor-components.md) covers more.

------
#### [ Before ]

To begin with, the **Point Light** component can't be edited in the viewport; the **Entity Inspector** is the sole place its properties change.

`Illustration: Decrease the area of effect of the Point Light component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/adding-component-mode.md)).(images/componentmode/programmers-guide-component-mode-1.png)`

------
#### [ After ]

Attach a Component Mode to the component and a manipulator appears that you click and drag to resize the **Point Light** component's area of effect.

`Illustration: Use manipulators to adjust the Point Light component in the viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/adding-component-mode.md)).(images/componentmode/programmers-guide-component-mode.png)`

To see which components ship with the engine, browse the [Component Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-components.md).

------
