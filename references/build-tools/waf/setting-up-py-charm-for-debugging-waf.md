# Setting Up PyCharm for Debugging Waf: Setting Up PyCharm for Debugging Waf

<a id="source-setting-up-pycharm-for-debugging-waf"></a> <a id="source-setting-up-pycharm-for-debugging-waf-1"></a>

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

PyCharm is a Python integrated development environment, and its graphical debugger comes in handy for debugging Waf.

**To set up PyCharm and Waf for debugging**

1. Download [PyCharm Community Edition].

1. Launch PyCharm.

1. From the welcome screen, choose **Open Directory**.

1. Browse to the `lumberyard_version\dev` directory. A `wscript` file and a `waf_branch_spec.py` file should be sitting under this folder.

1. Set up the Python interpreter.

1. Choose **File**, **Settings**, **Project:dev**, **Project Interpreter** to bring up the project interpreter page.

1. On the right of the **Project Interpreter**, click the gear [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md) icon and choose **Add...**.
Illustration: Screenshot displaying the gear icon to select. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Pick the **Existing environment** radio button, then click the ellipsis (**...**) icon just to the right of it.
Illustration: GUI display of the "Existing environment" radio button and the ellipsis button to the right of the "Interpreter" field. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Browse to the folder that holds the `python` executable. You'll find that executable under the path `lumberyard_version\dev\Tools\Python\3.7.5\platform`, the exact path varying by your platform. Keep the Python executable file in the same folder as the project, or running Waf may give you trouble.
Illustration: Window displaying the full directory tree and location of python.exe on Windows. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Set up a debugging profile for Waf.

1. To configure Waf for debugging, turn to the project explorer in the left pane.  If the project explorer isn't visible, press **Alt+1**).  Browse to the `\dev\Tools\Build\waf-<version>` node and expand it. Inside that node you should find a file called `lmbr_waf`.
Illustration: The lmbr_waf file ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Right-click **lmbr_waf** and choose **Create lmbr_waf**
**Note**
Hold on for the **Indexing...** operation to wrap up, since the option won't surface until it has. The bar along the bottom reports its status.
Illustration: Create lmbr_waf ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. In the **Create Run/Debug Configuration** dialog, make sure these values are set correctly:
      + **Allow parallel run** should be left unselected.
      + **Parameters** holds the command that runs Waf for the run/debug session.
      + **Python Interpreter** ought to be set to the interpreter you picked earlier.
      + The **Working directory** has to be the `dev` directory.
Illustration: Configure debugging ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Set up `wscript` files as debuggable Python files. To define the build rules per project, Waf uses files named `wscript`. Loaded dynamically as Python modules, they can be debugged the same way you would debug any other module.

1. Choose **File**, **Settings**, **Editor**, **File Types**.

1. Pick **Python** under **Recognized File Types**. To the right of the **Registered patterns** section, click the **+** icon to add a new file type.
Illustration:  ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Beneath **Registered Patterns**, click the green plus sign (**+**).

1. Within the **Add Wildcard** dialog box, type **wscript**.
Illustration: Add wscript wildcard ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-pycharm.md)).

1. Switch off **IncrediBuild**.

1. Open the `_WAF_/usersettings.options` file.

1. Confirm that `use_incredibuild = False`

1. (Optional) Turn on file outlining. Navigating source files gets easier with this feature.

To turn on file outlining, right-click the **Project** tab and choose **Show Members**.
