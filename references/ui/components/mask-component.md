# Mask: Mask

<a id="source-mask"></a> <a id="source-mask-1"></a>

Attaching a **Mask** component to an element lets you expose only the portions of its child elements (an image or some text, say) that fall inside the mask visual. Put differently, wherever the mask visual is opaque, it carves out a window-like shape, and the descendant elements show through only at that shape.

**To try finished, in-game canvases that use a **Mask** component**

1. [Open the Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md#project-configurator-launch-projects).

1. Once Lumberyard Editor is up, open the `UI` directory and load the **UiFeatures** level.

1. Press **Ctrl+G** to play the game.

1. Choose **Components**, **Other Components**, **Mask**.

1. Press **Esc** to exit the game.

**To open those same canvases within the **UI Editor****
+ Browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Mask` directory.

These are the canvases available to open:
+ `AlphaMask.uicanvas` – Demonstrates masking with a texture that carries an alpha channel.
+ `Basic.uicanvas` – A straightforward mask sample.
+ `ChildMaskElement.uicanvas` – Shows how a child element can draw the mask.
+ `ImageMode.uicanvas` – Covers the various image modes you can apply to the mask image.
+ `MaskingInteractables.uicanvas` – Illustrates the way masks behave alongside components.
+ `NestedMasks.uicanvas` – Demonstrates masks placed inside other masks.
+ `TextMask.uicanvas` – Uses text as the mask's visual component.

By default, adding a **Mask** component makes the element's own visual component the mask, which is typically an **Image** component. For a mask that isn't rectangular, point that **Image** component at a texture carrying an [alpha channel](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#alpha_channel) so transparent and opaque regions are defined. The mask visual then governs which parts of the child elements come through: only whatever overlaps the mask visual remains visible. Said another way, the opaque areas reveal the children while the transparent areas conceal them. A **Text** component or a **Particle Emitter** component can serve as the mask visual as well.

To animate a mask, make it movable. If you'd rather not drag all of its children along, supply a dedicated child element as a second mask visual on top of the visual already on the mask element. That child mask element may itself hold as many children as your mask visual requires.

A frequent pairing is a mask together with a [ScrollBox prefab element](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-scrollbox.md).

**To add simple mask with an Image component as the visual**

1. From the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md) toolbar, choose **New**, **Empty Element**; treat this as your parent element.

1. Over in the **Properties** pane, choose **Add Component**, **Image** to give it an **Image** component.

1. Choose **Add Component**, **Mask**.

1. To create a child element, right-click the parent and choose **New**, **Empty Element**.

1. With the child element selected, give it an **Image** component too.

1. Within the **Properties** pane, click the folder icon beside **Image**, **Sprite Path** and pick an image for the child element.

1. Open any image file from your current project directory.

1. Back on the parent element, in the **Properties** pane, use the folder icon next to **Image**, **Sprite Path** to choose the texture or image that will serve as the mask.

1. Open an image file in your current project directory. The mask image needs opaque regions (revealing the content of child elements) and transparent regions (hiding the content of child elements).

1. In the **Properties** pane, under **Mask**, select **Use alpha test**.

**To edit a Mask component**
Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **Mask** and set the parameters below as needed:
