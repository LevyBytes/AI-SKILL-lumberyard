# add_gui_commands: add_gui_commands

<a id="source-add_gui_commands"></a>

Attaches commands to the Cloud Canvas Resource Manager within Lumberyard Editor. The first time the resource manager window opens, Lumberyard Editor sets up the resource manager Python subsystem, which then calls `add_gui_commands`.

****

| Parameter | Description |
| --- | --- |
| handlers | A dictionary mapping user interface command names to the handler functions that act on them. The command names reach Python from the user interface. |
