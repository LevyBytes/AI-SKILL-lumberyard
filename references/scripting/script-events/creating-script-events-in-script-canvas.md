# Creating Script Events in Script Canvas: Creating Script Events in Script Canvas

<a id="source-creating-script-events-in-script-canvas"></a> <a id="source-creating-script-events-in-script-canvas-1"></a>

Within Lumberyard Editor, the Asset Editor is where you author script events.

**To create a script event**

1. From Lumberyard Editor, pick **Tools**, **Asset Editor**.

1. Inside the **Asset Editor**, pick **File**, **New**, **Script Events**.

1. Back in the **Asset Editor**, fill in the fields that describe your script event.
**Script Event Properties**

| Property | Description |
| --- | --- |
| **Name** | The name Lua and the **Node Palette** of the Script Canvas editor show for the script event. Use alphanumeric characters only, with no white space and no leading digit. |
| **Category** | The **Node Palette** category that lists the script events; defaults to **Script Events**. Nest categories as `category`/`sub_category`/`sub_category`. |
| **Tooltip** | Description shown when the pointer rests on the script event in the **Node Palette** or on its event node in a graph. |
| **Address Type** | (Optional) Data type of the value that addresses this script event: **String**, **Entity Id** or **Tag**. |
| **Events** | The events the scripting system sends and receives, defined the way functions are in a programming language. Each one can be dragged from the Script Canvas **Node Palette**. |

**Event Properties**

| Property | Description |
| --- | --- |
| **Name** | The event's name. |
| **Tooltip** | Description shown when the pointer rests on the event name. |
| **Return value type** | (Optional) Data type the event handler returns to the sender. When `Return Type` is not `None`, a value of that type must be connected from the receiver node to the sender node. |
| **Parameters** | The plus (+) icon adds parameters to the event function. |

**Parameter Properties**

| Property | Description |
| --- | --- |
| **Name** | The function parameter's name. |
| **Tooltip** | Description shown when the pointer rests on the parameter name. |
| **Type** | The parameter's data type. |

1. Pick **File**, **Save**, or hit **Ctrl+S**.

1. When the **Save As** dialog box appears, give your `.scriptevents` file a name and click **Save**.
**Note**
To confirm the script event asset wrote out properly, look to the bottom of the Asset Editor for an "`file_name.scriptevents` - Asset loaded!" message. Should the error Failed to save asset due to validation error appear instead, consult the Lumberyard Editor **Console** window or the `lumberyard_version\dev\Cache\project_name\pc\user\log\Editor.log` file for details.
