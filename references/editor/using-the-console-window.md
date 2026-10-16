# Using the Console Window

<a id="source-using-the-console-window"></a> <a id="source-using-the-console-window-1"></a> <a id="source-viewing-the-console-window"></a> <a id="source-exporting-all-console-commands-and-variables"></a> <a id="source-configuring-console-variables"></a> <a id="source-configuring-console-variables-in-the-console"></a> <a id="source-configuring-console-variables-in-configuration-files"></a>

Inside Lumberyard Editor, the console window keeps a running record of every editor command, process, and output. As an example, deleting an entity makes the console display the action and its output. The console also lets you enter or change console variables (CVARs). Console variables are a kind of variable you can adjust within Lumberyard Editor.

**Topics**
+ [Viewing the Console Window](using-the-console-window.md)
+ [Exporting All Console Commands and Variables](using-the-console-window.md)
+ [Configuring Console Variables](using-the-console-window.md)
+ [Console in Depth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/system-console.md)
+ [Console Variable Tutorial](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/system-cvar-tutorial.md)

### Viewing the Console Window

Commands can be typed straight into the console window, or you can search and edit console variables there.

**To view the console window**

1. In Lumberyard Editor, choose **Tools**, **Console**.

1. Click the **X** icon in the left corner to bring up the **Console Variables** window. That window lists every console variable available.

1. Type a name to look up a specific console variable. To find out more about it, hover over the name.

### Exporting All Console Commands and Variables

You can pull a full list of console commands and variables, complete with their descriptions and current values.

**To export a list of all console commands and variables**

1. In the **Console** window, enter the following command: DumpCommandsVars

1. Go to the `lumberyard_version\dev\` directory and open the `consolecommandandvars.txt` file.
**Example**

The file shows you the available commands and variables.

1. A sub-string parameter can be supplied to narrow the results you get. As an example, the DumpCommandsVars i_ command exports every command and variable starting with the prefix `i_`, such as `i_giveallitems` and `i_debug_projectiles`.

### Configuring Console Variables

Console variables can also be set from code or named in configuration files. They're applied in this order:

1. Configuration files:
   + The `game.cfg` file in your project directory
   + The `lumberyard_version\dev\system_gamesystem.cfg` file for your game system
   + The `lumberyard_version\dev\engine\config\user.cfg` file
   + The `level.cfg` file in your project's level directory

1. Code

1. Console variables typed directly into the console

That same execution order is also the override order. To illustrate, a console variable set in code outranks one from a configuration file (and within those files `level.cfg` outranks `user.cfg`, and so forth). A matching console variable in a flow graph beats the one set in code. Topping everything, a console variable typed right into the console overrides all the rest.

### Configuring Console Variables in the Console

You can assign values to console variables in the console to push changes into your level.

**To configure console variables in the console**
+ Do one of the following:
  + In the **Console Variables** window, find the variable name, double-click its value, and then type the value you want.
  + In the **Console** command line, type the console variable along with its value, and then press **Enter**. As an example, enter the r_DisplayInfo=1 command to surface debugging information in the viewport.

### Configuring Console Variables in Configuration Files

You can assign values to console variables inside the configuration files, such as the level configuration file (`level.cfg`).

**To configure console variables with a configuration file**

1. Go to the directory holding the configuration file. As an example, to configure the `level.cfg` file, go to the `lumberyard_version\dev\ProjectName\Levels\level_name` directory.

1. Open the file in a text editor, or create one.

1. Provide the console variable name along with its value. For example: `r_DisplayInfo=1` surfaces debugging information in the viewport.

1. Save the file.
