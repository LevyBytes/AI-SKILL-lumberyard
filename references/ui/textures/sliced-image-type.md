# Sliced Image Type: Sliced Image Type

<a id="source-sliced-image-type"></a> <a id="source-sliced-image-type-1"></a>

To resize certain images smartly, Lumberyard relies on slice resizing. Take the image below: widening it with ordinary resizing distorts the corners and edges.

![Image with corner detail.]

![Scaled without slice scaling.]

Slice resizing carves an image into nine sections that scale so the borders and corner details stay intact, sidestepping the distortion plain image scaling produces.

Here's how each section gets resized:
+ Both axes scale for the center section
+ No scaling at all happens on the corners
+ Only horizontal scaling applies to the top and bottom edges
+ Only vertical scaling applies to the left and right edges

For images carrying borders and detailed corners — rounded-corner buttons being a typical case — slice resizing is the right tool.

![Scaling of each section in slice scaling.]

![Scaled with slice scaling.]

The [Sprite Editor](sprite-editor.md) lets you reposition the sections by dragging the dotted lines across the preview image.

**Tip**
Your changes can be seen live. For that, switch the **Image** component's **ImageType** property to **Sliced** before opening the **Sprite Editor**.

![Select Sliced as your ImageType.]

![Preview your sliced image.]
