# Enabling and Disabling Effect Groups: Enabling and Disabling Effect Groups

<a id="source-enabling-and-disabling-effect-groups"></a> <a id="source-enabling-and-disabling-effect-groups-1"></a>

Turning effect groups on and off is done through the **Script Canvas** editor or with Lua scripting.

**To enable or disable effect groups with Script Canvas**

1. In Lumberyard Editor, open your level.

1. In the menu bar, choose **Tools**, **Script Canvas**.

1. In the **Script Canvas** editor, choose **File**, **New Script**.

1. Right-click the canvas, then search for and select these nodes:
   + **On Graph Start**
   + **[Enable Effect Group](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enable-effect-group-node.md)** or **[Disable Effect Group](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/disable-effect-group-node.md)**

1. For your script, do the following:

1. Drag from the **Out** pin on **On Graph Start** to wire it into the **In** pin on the **Enable/Disable Effect Group** node.

1. In the **Group Name** parameter, type the group's file path (for example, `Libs\PostEffectGroups\MyEffectGroup.xml`).

1. Save the script and attach it to an entity that carries the **[Script Canvas](../../scripting/script-canvas/script-canvas.md)** component.

1. Close the **Script Canvas** editor.

**Note**
You can also enable or disable an effect group by hand in Lumberyard Editor, running the Lua functions from the **Console** window. Mark each Lua command by putting the # character in front of it.
