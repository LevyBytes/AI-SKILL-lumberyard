# Using the Infinite Ocean Component with Script Canvas: Using the Infinite Ocean Component with Script Canvas

<a id="source-using-the-infinite-ocean-component-with-script-canvas"></a> <a id="source-using-the-infinite-ocean-component-with-script-canvas-1"></a>

Paired with the **Script Canvas** editor, the **Infinite Ocean** component lets you tweak its parameters at run time through a visual scripting workflow. The example that follows builds a Script Canvas script that grows and shrinks the ocean waves over time.

**To use the **Infinite Ocean** component with the Script Canvas editor**

1. Inside Lumberyard Editor, [create an entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) and add the **Infinite Ocean** component to it, making sure the component sits where it should in your level.

1. Within the Entity Inspector, set **Wave Size** to `0`. That flattens the ocean so the interaction between the **Script Canvas** editor and the component is easy to see.

1. Press **Add Component**, then pick the **[Script Canvas](../../engine-apis/lumberyard-programming-concepts-and-resources/entities-and-components.md)** component.

1. From the **Script Canvas** component, click its icon to bring up the **Script Canvas** editor.

1. Grab the entity that holds the **Infinite Ocean** component and drop it onto the **Script Canvas** editor.

1. Inside the **Script Canvas** editor, save the file under the name `oceanscript.scriptcanvas`.

1. Within the **Node Palette**, look up the **On Entity Activated** node and drop it onto the canvas.

1. On the canvas, take **Get** from the **Ocean EntityRef** node and wire it into the **Source** pin on the **Game Entity** node.

1. Within the **Node Palette**, look up the **Timer** node and drop it onto the canvas.

1. On the canvas, run the **Out** pin of the **Game Entity** node into the **Start** pin of the **Timer** node.

1. Within the **Node Palette**, look up the **Sin** node and drop it onto the canvas. This node hands back a value that rises and falls.

1. On the canvas, run the **Out** pin of the **Timer** node into the **In** pin of the **Sin** node.

1. Wire the **Seconds** pin into the **Angle** pin on the **Sin** node.
**Note**
Values returned by the **Sin** node swing –/+. Negative numbers break the **Wave Size** parameter, so add the **Add** node to guarantee only positive values come through.

1. Within the **Node Palette**, look up the **Add** node and drop it onto the canvas.

1. On the canvas, run the **Out** pin of the **Sin** node into the **In** pin of the **Add** node.

1. Wire the **Angle** pin into the **Value A** pin on the **Add** node.

1. On the **Add** node, set **Value B** to `1.0`. Doing so slides the sine wave from (`-1.0` to `1.0`) up to (`0.00` to `2.00`).

1. Within the **Node Palette**, look up the **SetAnimationWavesSize** node and drop it onto the canvas.

1. On the canvas, run the **Out** pin of the **Add** node into the **In** pin of the **SetAnimationWavesSize** node.

1. Wire the **Result** pin into the **Number:0** pin on the **SetAnimationWavesSize** node.

Your finished script should resemble this:
Illustration: Example Script Canvas script for working with the Infinite Ocean component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/infinite-ocean-component-working-with-script-canvas.md)).

1. Save your script.

1. Within the **Entity Inspector**, choose the entity carrying the **Script Canvas** component. Hit the browse (**...**) button, browse to the `oceanscript.scriptcanvas` file, select `oceanscript.scriptcanvas`, then click **OK**.

1. Launch the game by pressing **Ctrl+G**. Watch the ocean waves swell and shrink over time.
