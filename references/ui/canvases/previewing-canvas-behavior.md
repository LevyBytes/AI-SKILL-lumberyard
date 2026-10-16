# Previewing Canvas Behavior: Previewing Canvas Behavior, Animation List, Action Log

<a id="source-previewing-canvas-behavior"></a> <a id="source-previewing-canvas-behavior-1"></a> <a id="source-animation-list"></a> <a id="source-action-log"></a>

When you switch the **UI Editor** into **Preview**, the canvas elements behave exactly as they would in the running game.

Give these a try:
+ Hover over an interactive element to surface its hover state.
+ Click an interactive element to surface its pressed state.
+ Drag sliders around.
+ Type and edit text.
+ Drive the UI with keyboard, mouse, or gamepad.

**Note**
When an interactive component has its **Input enabled** setting cleared (unchecked), that element renders in its disabled state and ignores hover or click actions.

### Animation List

Every UI animation sequence on the canvas you're previewing shows up in the **Animation List** pane. Pick a sequence to reach its reset, play, pause, and set-to-end controls. Holding **Ctrl** or **Shift** lets you select and drive several animations together. Animations can also run independently and at the same time, so one can play while you pause another.

### Action Log

Actions produced as you interact with interactive elements on the canvas during **Preview** are recorded in the **Action Log** pane. These entries let the canvas designer confirm that the right actions fire.

For this to work, the interactive element's properties need text strings typed into their **Actions** section.

**To enable Action Log entries**

1. From the **UI Editor** viewport or **Hierarchy** pane, pick the element carrying the interactive component.

1. Within the **Properties** pane, under the **Actions** category, type a text string for each action you want logged.

These strings are entirely up to you; enter whatever wording helps you confirm the correct actions are firing.

As an example, in the image below **EnablerChanged** shows up each time the **Enable Input** check box flips state (off to on, or on to off). **EnablerOn** appears when the box is checked, and **EnablerOff** appears when it's cleared.

While in **Preview**, Script Canvas and Lua scripts stay inactive. Anything you do inside canvas **Preview** leaves everything outside the canvas untouched.
