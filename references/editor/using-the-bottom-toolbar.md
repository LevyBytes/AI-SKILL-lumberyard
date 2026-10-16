# Using the Bottom Toolbar

<a id="source-using-the-bottom-toolbar"></a> <a id="source-using-the-bottom-toolbar-1"></a> <a id="source-status"></a> <a id="source-coordinatestransforms"></a> <a id="source-set-vector"></a> <a id="source-goto-position"></a> <a id="source-lock-selection"></a> <a id="source-lock-axis-vectors"></a> <a id="source-speed-control"></a> <a id="source-terrain-collision"></a> <a id="source-move-player-and-camera-separately"></a> <a id="source-simulate"></a> <a id="source-mute-audio"></a> <a id="source-vr-preview"></a>

Lumberyard Editor carries a bottom toolbar that reports status and offers the features listed below.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbar-bottom.md)

### Status

The **status** bar (A) tells you how many entities are selected and surfaces usage hints for Lumberyard Editor's buttons and menu items.

### Coordinates/Transforms

The **coordinates/transform** area (B) reports the cursor's position or a transform's status, and lets you type in new transform values. What these fields hold shifts with your task:
+ As you create an entity or glide the mouse across the viewport, these fields report the cursor's spot in absolute world coordinates.
+ As you translate an entity by dragging it through the viewport, these fields report the entity's spot in absolute world coordinates.
+ Mid-transform on an entity, these fields turn into spinners you can type values into directly or change with the mouse wheel.
+ With a transform button active and several entities selected, these fields report the first selection's transform values.

### Set Vector

The **Set Vector** button (C) lets you set position, rotation, or scale on the selected entities.

### Goto Position

The **Goto Position** button (D) brings up the **Go to position** dialog box for setting a world position and rotation for the perspective view. Type in floating-point coordinates and rotation, or dial the values with the spinners. Click the **Go To** button and the viewport jumps to those coordinates and rotates the view at once.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbar-bottom.md)

### Lock Selection

The **Lock Selection** button (E) switches selection locking on, keeping you from accidentally picking something else in a level.

With your selection locked, you can click or drag the mouse anywhere across the viewport and keep your selection intact. To clear or change your selection, click **Lock Selection** once more to unlock it.

### Lock Axis Vectors

The **Lock Axis Vectors** button (F) keeps scale operations uniform.

### Speed Control

The **Speed** button (G) lets you adjust how fast the viewport moves. Pick a preset speed from the list, type a value into the field, or nudge the speed up or down with the spinners.

### Terrain Collision

The **Enable Terrain Camera Collision** button (H) switches terrain collision on to stop the camera from dropping below the terrain surface.

### Move Player and Camera Separately

The **Move Player and Camera Separately** button (I) lets the viewport camera move independently of the player entity.

### Simulate

The **Simulate** button (J) switches physics simulation and AI on, letting you try out physics and AI behavior right in the editor without entering game mode.

### Mute Audio

The **Mute Audio** button (K) mutes audio across both editor and play mode.

### VR Preview

The **VR Preview** button (L) shows your project in [virtual reality mode](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-preview.md) once a [virtual reality](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality.md) gem is enabled.
