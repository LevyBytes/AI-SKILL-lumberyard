# Searching for UI Elements: Searching for UI Elements

<a id="source-searching-for-ui-elements"></a> <a id="source-searching-for-ui-elements-1"></a>

Filtering by a UI element's name or by the components attached to it is how you locate elements. The **Find Element** tool lays out the active UI canvas's elements as a hierarchy.

**To open the **Find Element** tool**
+ Within the **UI Editor**, pick any one of these:
  + From the menu, pick **Edit** and then **Find Elements**.
  + Hit **Ctrl+F**.

At first the tree view holds every UI element in the currently active canvas.

**To filter by UI element name**
+ Type the name into the search filter box.

Elements whose names include the typed text stay on screen; the rest disappear.

**To filter by component**

1. Click the filter button beside the search filter box.

1. From the menu that pops up, pick one or more components.

Elements carrying the chosen components remain visible while the others are hidden.
**Note**
For selection, the **Find Element** tool only lists components that the active canvas's UI elements actually use.

Elements failing the search criteria are normally hidden, but a non-matching parent stays on screen when one of its children matches—this preserves the tree structure that displays the elements. Matching elements that are shown render in white text, while non-matching elements kept around purely to hold the tree together render in gray.

Once you've picked one or more UI elements, you can carry that selection over into your **UI Editor** hierarchy.

**To transfer your selections to the **Hierarchy** panel**

1. Within the **Find Elements** tool, pick one or more UI elements. Hold **Ctrl** to grab several at once.

1. Choose **Select in Hiearchy**.

The **Hierarchy** panel comes up with those same UI elements selected.
