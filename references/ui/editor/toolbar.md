# Toolbar: Toolbar, Interaction Modes, Alignment Tool

<a id="source-toolbar"></a> <a id="source-toolbar-1"></a> <a id="source-interaction-modes"></a> <a id="source-alignment-tool"></a>

The **UI Editor** toolbar carries interaction modes. Whichever mode is active dictates how you can work with the UI elements on your canvas.

**Select**
Pick elements on your canvas. Here, selecting is the only thing you can do to UI elements.

**Move**
Pick and reposition UI elements. Moving an element changes its offset. While in **Move** mode the anchor widget is visible but disabled, so you can't interact with it.
The ways to move UI elements are:
+ Pick an element and drag it to a new spot.
+ Grab a single axis (X, Y, or Z) on the axis gizmo and drag along just that axis.
+ Nudge the chosen element with the keyboard arrows.
+ Select several elements and line them up via the [Alignment Tool](toolbar.md).

**Rotate**
Pick and rotate UI elements.

**Resize**
Pick and resize UI elements. Resizing alters the element's offsets.

**Anchor**
Pick and move UI elements by their anchors. With one element selected, the anchor widget turns blue and you can work directly with that element; with several selected, the anchor widget is disabled.
While in **Anchor** mode you manipulate UI elements the same way as in **Move** mode.

### Alignment Tool

The alignment tool is a cluster of buttons on the **UI Editor**'s toolbar.

These tools switch on once your interaction mode is **Move** or **Anchor** and you've selected two or more movable elements.

**Note**
One kind of element you can't move is one governed by a parent layout element.

These tools let you align elements by matching up their:
+ Top edges
+ Elements' horizontal centers
+ Bottom edges
+ Left edges
+ Elements' vertical centers
+ Right edges

**To align objects**

1. Choose one of these interaction modes:
   + **Move**
   + **Anchor**

1. On your canvas, pick two or more movable elements.

The toolbar's alignment tools switch on.

1. Click an alignment button.

How the alignment tool repositions elements hinges on your active interaction mode. Under **Move**, elements shift by their offsets; under **Anchor**, they shift by their anchors.

Picturing a bounding rectangle helps clarify how the alignment tool decides where elements land.

Imagine a gray bounding rectangle wrapping around the elements inside it.

Align vertically by the elements' centers and they all center on the bounding rectangle's center, which keeps its original spot.

Align vertically by the elements' right edges and each element's right edge lines up with the bounding rectangle's right edge.
