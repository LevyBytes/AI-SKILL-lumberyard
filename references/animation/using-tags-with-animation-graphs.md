# Using Tags with Animation Graphs: Using Tags with Animation Graphs, Adding Tags, Adding Conditions to Tags

<a id="source-using-tags-with-animation-graphs"></a> <a id="source-using-tags-with-animation-graphs-1"></a> <a id="source-adding-tags"></a> <a id="source-adding-conditions-to-tags"></a>

****

| --- |
| This capability ships as a [preview] release, so expect it to change.  |

Within the **Animation Editor**, tags give you a way to record what state a character is in right now and to govern how it moves between states. A tag behaves as a Boolean flag that sits in one of two positions — active (enabled) or inactive (disabled). Happy, Holding Sword, and Left Leg Injured are the kinds of labels a tag might carry.

### Adding Tags

Under the hood, each tag corresponds to an animation graph parameter. Defining a parameter lets you hand a distinct value to every entity that shares one animation graph and that same parameter. Take the **Speed** parameter as an example: each entity driving the graph can run at its own value. The same goes for tags — you might leave Holding Sword active on one entity while Happy is the active tag on another. Parameters are covered in more depth under [About Parameters](animation-editor-concepts-and-terms/animation-graph-nodes.md).

**To create a tag**

1. Open the **Animation Editor** from the **Tools** menu in Lumberyard Editor.

1. Over in the **Parameters** pane of the **Animation Editor**, press the **+** button.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-using-tags.md)

1. When the **Create Parameter** dialog box appears, fill it in as follows:

1. Set **Value type** to **Tag**.

1. Give your tag a name under **Name**.

1. Optionally type a note for the tag under **Description**.

1. Under **Default**, tick the check box if you want the tag enabled.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-using-tags.md)

1. Choose **Create**.

### Adding Conditions to Tags

Tag conditions are the mechanism that lets the state machine swap which state is active. For instance, you can pick one jump animation or another according to which tag is on — reaching Awesome Jump would mean turning on the Freaky, Awesome, and Happy tags.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-using-tags.md)

Tags also combine with wildcard transitions, which is handy for singling out a state that every other state should be able to reach. By wildcard transition we mean a transition that may start from any node. In the figure above, the arrow placed to the left of **Idle** is that wildcard transition — so any state can move into **Idle** as long as the wildcard transition's condition holds.

Two attributes make up a tag condition: test function and tags.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-using-tags.md)

**Test Function**
Sets which tag status is needed for the condition to pass.

These are the choices on offer:
+ **All tags active** – Unless every tag is active, the condition stops the change.
+ **One or more tags inactive** – The change is blocked unless a minimum of one tag is inactive.
+ **One or more tags active** – The change is blocked unless a minimum of one tag is active.
+ **No tag active** – Unless every tag is inactive, the condition stops the change.

**Tags**
Names the tags that the condition looks at.

To attach a tag to a condition, first click the transition line running between your nodes. Then, in the **Attributes** pane, choose the values you intend to apply.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-using-tags.md)

**Note**
Only tags already present in the **Parameters** pane are selectable here. See [Adding Tags](using-tags-with-animation-graphs.md) for more.
