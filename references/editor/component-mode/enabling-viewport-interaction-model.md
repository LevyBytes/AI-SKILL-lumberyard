# Enabling Viewport Interaction Model: Enabling Viewport Interaction Model

<a id="source-enabling-viewport-interaction-model"></a> <a id="source-enabling-viewport-interaction-model-1"></a>

Out of the box, the editor ships with the Viewport Interaction Model turned off. You switch it on from the **Global Preferences** window.

**To enable the Viewport Interaction Model**

1. From Lumberyard Editor, follow **Edit**, **Editor Settings**, **Global Preferences** to bring up the **Preferences** window.

1. Tick **Enable New Viewport Interaction Model (EXPERIMENTAL)**.

1. Relaunch Lumberyard Editor.

1. Open a level, then in the **Asset Browser** select two assets and drag them into the viewport.

1. Click an entity inside the viewport. A manipulator shows up on it, and the entity becomes locked for editing. Clicking a different entity in the viewport leaves the first one still selected.

The shortcuts below apply to whichever entity is selected.

| Shortcut | Description |
| --- | --- |
| Press **Space** or **Esc**. | Deselects the entity. Double-clicking also deselects it. |
| Hold **Ctrl**, then click and drag the manipulator in the viewport. | Grabs the manipulator so it moves on its own, independent of the entity. |
| Hold **Alt** and click a target entity. | With an entity or group selected, moves the manipulator to the clicked entity, which becomes the reference space for the selection. See Using Custom Reference Spaces. |
