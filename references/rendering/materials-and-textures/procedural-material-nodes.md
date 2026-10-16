# Procedural Material Nodes: Procedural Material Nodes

<a id="source-procedural-material-nodes"></a> <a id="source-procedural-material-nodes-1"></a>

For procedurally-generated materials, Lumberyard works with [Allegorithmic Substance]. A procedural material is one whose textures you can alter while the game runs.

Author procedural materials in the Allegorithmic Substance Designer, then bring them into Lumberyard Editor. From there, either the **Script Canvas** editor or Lua can tweak the procedural material's textures at runtime.

The feature depends on the Allegorithmic Substance gem being enabled. See [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md) for details.

For further reading, see [Working with Substances](working-with-substances/creating-substances-for-lumberyard.md) and [Lumberyard Substance Integration].

**To work with procedural materials in scripts**

1. **Reference the procedural material file**

Point at the procedural material using the **[Find by Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/find-by-name-procedural-material-node.md)** node or the **[Find by Name and Index](procedural/find-by-name-and-index.md)** node.

1. **Modify the parameter values for the procedural material**

Adjust the procedural material's parameter values through the **Set Input &lt;Type&gt;** nodes. Whatever you enter in those nodes drives the parameters that refresh the procedural material's textures. Several procedural materials can have their parameters changed within one frame.
**Note**
*Input parameters* are the ones you change on the procedural material. Look them up for a given material in the **Substance Editor**. As an example, the `brickWall_04` sample procedural material exposes input parameters like **Age**, **Mortar**, and **Depth**.
To change these input parameters at runtime, hand the parameter name and value to a node such as **[Set Input Number](procedural/set-input-number.md)**.

1. **Render the procedural materials**

After dialing in the changes you want, refresh the procedural material's texture with the **[Render Asynchronous](procedural/render-asynchronous.md)** node or the **[Render Synchronous](procedural/render-synchronous.md)** node. A render node covers every procedural material whose parameters changed, so call one no more than once per frame.

**Example**
Bundled with the Allegorithmic Substance gem is a sample procedural material called `brickWall_04`. Import it into Lumberyard and write a script that gradually shifts the **Age** and **Mortar** input parameter values so the wall looks like it is eroding over time.

The example script below produces that effect.

1. The **Find by Name and Index** node (1) pulls the `brickWall_04` procedural material and routes it to all of the **Set Input Number** nodes (3, 4, 6, 7).

1. Across four seconds, the **Duration** node (2) drives the aging through its **Out** pin, fired each frame, then signals completion on its **Done** pin.

1. Over those four seconds, the first **Set Input Number** node (3) ramps the **Age** parameter from `0` to `0.5`.

1. Over those four seconds, the second **Set Input Number** node (4) ramps the **Mortar** parameter from `0` to `1`.

1. The **Render Asynchronous** node (5) pushes these edits into the procedural material's textures.

1. On the **Duration** node (2), the **Done** pin kicks off one final update carrying the closing **Age** value of `0.5` (node 6) and the **Mortar** value of `1.0` (node 7).

1. With its **Force** parameter switched on, the **Render Asynchronous** node (8) pushes these edits into the procedural material's textures.
**Note**
Steps 6 and 7 aren't always needed; they simply show how the **Render Asynchronous** node's **Force** parameter can guarantee a final update lands. For more, see **[Render Asynchronous](procedural/render-asynchronous.md)**.

**Topics**
+ [Find by Name](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/find-by-name-procedural-material-node.md)
+ [Find by Name and Index](procedural/find-by-name-and-index.md)
+ [Get Input Color](procedural/get-input-color.md)
+ [Get Input Number](procedural/get-input-number.md)
+ [Get Input String](procedural/get-input-string.md)
+ [Get Input Vector2](procedural/get-input-vector2.md)
+ [Get Input Vector3](procedural/get-input-vector3.md)
+ [Get Input Vector4](procedural/get-input-vector4.md)
+ [On Render Finished](procedural/on-render-finished.md)
+ [Render Asynchronous](procedural/render-asynchronous.md)
+ [Render Synchronous](procedural/render-synchronous.md)
+ [Set Input Color](procedural/set-input-color.md)
+ [Set Input Number](procedural/set-input-number.md)
+ [Set Input String](procedural/set-input-string.md)
+ [Set Input Vector2](procedural/set-input-vector2.md)
+ [Set Input Vector3](procedural/set-input-vector3.md)
+ [Set Input Vector4](procedural/set-input-vector4.md)
