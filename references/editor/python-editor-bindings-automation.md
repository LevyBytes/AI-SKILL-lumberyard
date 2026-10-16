# Automating the Lumberyard Editor with the Python Editor Bindings gem

<a id="source-automating-the-lumberyard-editor-with-the-python-editor-bindings-gem"></a> <a id="source-automating-the-lumberyard-editor-with-the-python-editor-bindings-gem-1"></a> <a id="source-enable-editor-automation"></a> <a id="source-use-editor-automation"></a>

A number of Lumberyard Editor tasks are repetitive or easy to automate, and to enable that, Lumberyard can script the editor through Python bindings into the underlying editor implementation. The **PythonEditorBindings** gem turns these bindings on, and you reach them through a Python 3 library embedded inside the editor. You can use a Python REPL from an in-editor console, or pass the editor a launch argument that loads and runs a Python script as it boots.

### Enable editor automation

To switch editor automation on, select the **PythonEditorBindings** gem for your project and then rebuild the editor. The Python bindings don't require any particular configuration (debug, profile, release) to work. Because a gem you pick for your project is what enables the bindings, be sure that gem is turned on for *every* project you plan to automate.

**Important**
To use the editor bindings, your Lumberyard installation has to be set up so it can build the editor and tools. See [Running Lumberyard Setup Assistant](../setup/running-lumberyard-setup-assistant.md) for details.

### Use editor automation

The simplest on-ramp to editor automation is the REPL built into the Lumberyard Editor, where you can experiment with a few commands. Open it by selecting **Tools** > **Other** > **Python Console**. The Python console opens in a fresh editor view that gives you a console showing Python output, the REPL input, and a complete reference of the commands on offer. Reach that reference by selecting the **?** icon at the lower-right of the console.

You can also pull up a set of available scripts, samples for common editor tasks among them, by selecting **Tools** > **Other** > **Python Scripts**. Where these scripts live depends on their scope. Scripts scoped to just your project sit in the `lumberyard_install\dev\Editor\Scripts` directory, while scripts intended to ship alongside a gem sit at `lumberyard_install\dev\Gems\gem\gemname\Editor\Scripts`.

The event bus (EBus) system is the main driver behind editor automation. Before you dig into the editor bindings, get comfortable with the EBus basics from [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md). To read up on some of the specific busses the editor automation system uses, look over the [Python Editor Bindings gem examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/editor-automation-examples.md).
