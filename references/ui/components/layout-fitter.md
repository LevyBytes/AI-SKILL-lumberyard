# LayoutFitter: LayoutFitter

<a id="source-layoutfitter"></a> <a id="source-layoutfitter-1"></a>

Add the **LayoutFitter** component to an element to make it resize itself to fit its content. Use it together with components that supply cell sizing data — the **Text** component, the **Image** component (with **ImageType** set to **Fixed**), or the **Layout** components (**Cell**, **Row**, **Column**, **Grid**).

For an in-game example of a finished canvas using the **LayoutFitter** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Fitter**. Hit **Esc** to leave the game.

To open that same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `\fitter.uicanvas` file.

![Image not found]

**To edit a layout fitter component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **LayoutFitter** and set the following as needed:
****Horizontal Fit****
Tick the check box and the element's width shrinks or grows to match its content.
****Vertical Fit****
Tick the check box and the element's height shrinks or grows to match its content.
