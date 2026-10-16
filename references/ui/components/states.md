# States: States

<a id="source-states"></a> <a id="source-states-1"></a>

The **States** group of properties sets how the interactive element and its child UI elements look while the element sits in the **Hover**, **Pressed**, and **Disabled** states.

A visual element's normal look — a visual element being one that carries a visual component such as image or text — comes from that visual component's own properties. Some of those properties, though, can be overridden by an interactive component that's in the **Hover**, **Pressed**, and **Disabled** states.

The **Hover**, **Pressed**, and **Disabled** states each hold a list of **state actions** that define how that state looks and that override the matching property on the visual component:
+ **Color** – An RGB tint
+ **Alpha** – The opacity level
+ **Sprite** – The texture used
+ **Font** – The typeface plus its font effect (on a text component, say)

Each **state action** — **Color**, **Alpha**, **Sprite**, and **Font** — carries a **Target** property naming the visual element it should affect. The choices include the current element, shown as **&lt;This element&gt;**, along with its children and their descendants. The **Target** property lets you pick exactly which visual element to override.

Take the button [prefab](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-prefabs.md), for example: its top element, named **Button**, has a visual component that sets its color, plus a child element with a text component that sets the button's text (and that text's color). That top element (**Button**) also holds the **Interactable** component. Depending on what you pick from the list, the **color** state action's **Target** can override the color of either the **Button** element or the **Text** element.

![Image not found]

The first time you add an interactive component to an element, it comes with no **state actions**. You add state actions yourself for whichever states you mean to use and adjust.

**To add a state action to a state**

In the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), in the **Properties** pane, under the interactive component's name (for example, **Button**), do the following:

1. Under **Interactable**, **States**, hit **Add new element** (the green **+**).

1. Choose one of these from the list: **Color**, **Font**, **Sprite**, **Alpha**.
![Image not found]

**To delete a state action**
+ Next to the state action you no longer want, hit **Remove element** (the red x).

**To clear all state actions from a state**
+ Next to the state you'd like emptied of every state action, hit **Clear container** (the box icon).
