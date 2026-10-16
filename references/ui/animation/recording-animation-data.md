# Recording Animation Data: Recording Animation Data

<a id="source-recording-animation-data"></a> <a id="source-recording-animation-data-1"></a>

Recording animation generally breaks down into three steps:

1. Create a new animation sequence.

1. Add a UI element to that sequence.

1. Turn on animation recording to capture changes in the element properties.

Adding a UI element brings a node into the sequence as well. From then on, whenever you enter record mode, a track is added to your animation automatically for every change you make to that UI element — you never have to add tracks by hand. For more, see [Using the Node Pane](../editor/using-the-node-pane.md).

A new animation sequence can be created from the **Animation Editor** menu or its toolbar.

**To create a new animation sequence**
In the [**Animation Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animation.md), do one of the following:
+ From the **Sequence** menu, choose **New Sequence**.
+ Click the **Add Sequence** icon on the toolbar.

**To add a UI element to the sequence**

1. From the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), select the UI element you want to animate.

1. Over in the **Animation Editor**, right-click the sequence you created and choose **Add Selected UI Element(s)**.

**To record an animation sequence**

1. On the **Animation Editor** toolbar, click the **Record** icon.

1. Within the **UI Editor**, use either the **Properties** pane or the viewport pane to alter the selected UI element.

1. Once every change is made, click the **Stop** icon on the **Animation Editor** toolbar.

**Note**
As of the current release, not every component property is recordable. Enumerated values, such as an image component's image type, for example, cannot be animated.

Once a track is recorded, it shows up beneath its UI element. Your current animation sequences are listed in the node pane. For more on the **Node Pane**, see [Using the Node Pane](../editor/using-the-node-pane.md)
