# Creating Custom Script Canvas Nodes In A Gem, Implementing Node Behavior, Node Contracts, Node Libraries ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Custom Script Canvas Nodes in a Gem; Implementing Node Behavior; Node Contracts; Node Libraries; Script Canvas Editor Interface; Editor Reference; Script Canvas Errors and Troubleshooting.

## Creating Custom Script Canvas Nodes in a Gem

### Creating Custom Script Canvas Nodes in a Gem

For a gem to support custom Script Canvas nodes, you have to point it at a Script Canvas dependency and then set up Waf. The walkthrough that follows uses the Starting Point Input Gem to illustrate.

**To create a Script Canvas dependency for a gem**

1. Open the gem's `gem.json` file. (You can reference the source at `\dev\Gems\StartingPointInput\gem.json`.)

```
   {
       "Dependencies": [
           {
               "Uuid": "59b1b2acc1974aae9f18faddcaddac5b",
               "VersionConstraints": [
                   "~>0.1"
               ],
               "_comment": "InputManagementFramework"
           },
           {
               "Uuid" : "869a0d0ec11a45c299917d45c81555e6",
               "VersionConstraints" : [">=0.1.0"],
               "_comment" : "ScriptCanvas"
           }
       ],

"GemFormatVersion": 3,
       "Uuid": "09f4bedeee614358bc36788e77f97e51",
       "Name": "StartingPointInput",
       "Version": "0.1.0",
       "LinkType": "Dynamic",
       "EditorModule": true,
       "DisplayName": "Starting Point Input",
       "Tags": ["Input","Starting Point"],
       "Summary": "The Starting Point Input Gem works with the Input Management Framework Gem to interpret raw input and convert it to input events such as pressed, released, and held.",
       "IconPath": "preview.png"
   }
   ```

1. Within the `Dependencies` key near the top of the file, insert the Script Canvas entry shown here:

```
           {
               "Uuid" : "869a0d0ec11a45c299917d45c81555e6",
               "VersionConstraints" : [">=0.1.0"],
               "_comment" : "ScriptCanvas"
           }
   ```
**Note**
For this dependency to work, the Script Canvas Gem has to be turned on in the Project Configurator whenever your gem is turned on.

1. Set up Waf so it can locate the path to the `AzCodeGeneration` driver. The Starting Point Input Gem's `.wscript` file is a good model to copy.

The complete `.wscript` file is reproduced below, with the individual substeps explained afterward.

```
   def build(bld):
   ########################################################################################
   # Need to build a /dev relative path; otherwise, a gem/code relative path is used.
   ########################################################################################
       import os
       driver_node = bld.path.find_or_declare('Gems/ScriptCanvas/Code/Include/ScriptCanvas/')
       gem_node = bld.path.find_or_declare('Gems/StartingPointInput/Code/')
       script_canvas_dir = driver_node.path_from(gem_node)
   ########################################################################################
       AZ_CODEGEN_ARGS = az_code_gen = [{
                   'files'   : ['Source/InputNode.h',],
                   'scripts' : [os.path.join(script_canvas_dir, 'CodeGen/Drivers/ScriptCanvasNode.py')],
                   'arguments' : [
                                   #'-OnlyRunDiagnosticsOnMainFile=true',
                                   #'-SuppressDiagnostics=false',
                                   #'-SuppressErrorsAsWarnings=false',
                                   #'-output-redirection=file',
                                   '-SuppressIncludeNotFoundError=false',
                               ],
                   'options' : ['PrintOutputRedirectionFile']
               }]
       bld.DefineGem(
           use    = [ 'AzFramework', 'ScriptCanvas' ],
           includes = [ bld.Path('Code/CryEngine/CryAction'),
                        bld.Path('Code/CryEngine')
                         ],
           export_includes = [bld.Path('Code/CryEngine')],
           # Suppressing level 1 warning C4351 on windows
           # new behavior: elements of array 'array' will be default initialized
           # https://msdn.microsoft.com/en-us/library/1ywe7hcy.aspx
           win_cxxflags = ['/wd4351'],
           features        = ['az_code_gen'],
           win_defines = [],
           file_list = [ 'startingpointinput.waf_files' ],
           test_all_file_list  = ['startingpointinput_tests.waf_files'],
           az_code_gen = AZ_CODEGEN_ARGS,
           ########################################
           # Editor Gem configuration
           editor = dict(
               az_code_gen = AZ_CODEGEN_ARGS,
               file_list = [ 'startingpointinput_editor.waf_files' ],
           )
           ########################################
       )
   ```

1. The first block of the `.wscript` file points AZ Code Generator at the Script Canvas drivers and templates. This block can't be skipped.

```
      import os
          driver_node = bld.path.find_or_declare('Gems/ScriptCanvas/Code/Include/ScriptCanvas/')
          gem_node = bld.path.find_or_declare('Gems/StartingPointInput/Code/')
          script_canvas_dir = driver_node.path_from(gem_node)
      ```

1. In the following block, build a configuration object naming the files AZ Code Generator should process. For the sake of build speed, AZ Code Generator only touches files you call out in the wscript file. That means the `files` section must list the source file of every new node you want AZ Code Generator to run on:

```
      AZ_CODEGEN_ARGS = az_code_gen = [{
                      'files'   : ['Source/InputNode.h',],
                      'scripts' : [os.path.join(script_canvas_dir, 'CodeGen/Drivers/ScriptCanvasNode.py')],
                  }]
      # Note: Only the files specified in the above 'files' section will be run through AZ Code Generator !
      ```

1. Wire the gem up to use AZ Code Generator.

```
      use             = [ 'AzFramework', 'ScriptCanvas' ],  # Ensures that the core ScriptCanvas code is statically linked.
      features        = ['az_code_gen'], # Enables AZ Code Generator for this gem.
      az_code_gen     = AZ_CODEGEN_ARGS, # Applies the configuration parameters that you previously defined.
      ```

1. The final block supplies the Editor Gem's configuration.

```
      editor = dict(
          az_code_gen = AZ_CODEGEN_ARGS,
          file_list = [ 'startingpointinput_editor.waf_files' ],
      )
      ```

Because Script Canvas serves both as an edit-time tool and as a runtime system, your gem has to ship an Editor Gem. That way the right `.dll` files, carrying the relevant symbols, load both during compilation and at run time.

## Implementing Node Behavior

### Implementing Node Behavior

Once the node's topology is in place, you can turn your attention to coding what the node actually does.

### Adding Slots

Beyond setting up topology with AZ Code Generator, you may also add execution and/or data slots by hand if that suits you better. The example below, drawn from the **IsNull** logic node, attaches a **Reference** input slot for the data reference plus an **Is Null** output slot. That output slot hands back a Boolean based on how the input data evaluates. The source sits at `\dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Logic\IsNull.cpp`.

```
void IsNull::OnInit()
{
    AZStd::vector<ContractDescriptor> contracts;
    auto func = []() { return aznew IsReferenceTypeContract(); };
    ContractDescriptor descriptor{ AZStd::move(func) };
    contracts.emplace_back(descriptor);
    AddInputDatumUntypedSlot("Reference", &contracts);
    AddOutputTypeSlot("Is Null", "", AZStd::move(Data::Type::Boolean()), OutputStorage::Optional);
}
```

Once the node initializes, those added slots turn up in the Script Canvas editor.

![[Slots added to the Is Null node]]

### Receiving Input Signals

A node receives an input signal whenever one of its execution slots fires. Work out which signal fired by implementing `OnInputSignal`, as below.

```
void OnInputSignal(const SlotId&) override;
```

For the input signal's ID, AZ Code Generator supplies handy helper functions inside a namespace tied to the generated node. Those helpers make reaching a node's properties and slot IDs straightforward.

Take the **Delay** node: it has two input slots that can fire — **In** and **Reset**.

![[Delay node In and Reset input slots]]

In the code that follows, the **Delay** node's **In** and **Reset** slots call the generated helpers `CountdownProperty::GetInSlotId(this)`; and `CountdownProperty::GetResetSlotId(this)`; to obtain their IDs. The source comes from `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time\Countdown.cpp`.

```
void Countdown::OnInputSignal(const SlotId& slot)
{
    const SlotId& inSlotId = CountdownProperty::GetInSlotId(this);
    const SlotId& resetSlotId = CountdownProperty::GetResetSlotId(this);
    if (slot == resetSlotId || (slot == inSlotId && !AZ::TickBus::Handler::BusIsConnected()))
    {
        // Disconnect required when resetting
        AZ::TickBus::Handler::BusDisconnect();
        m_countdownSeconds = CountdownProperty::GetTime(this);
        m_looping = CountdownProperty::GetLoop(this);
        m_holdTime = CountdownProperty::GetHold(this);
        m_currentTime = m_countdownSeconds;
        AZ::TickBus::Handler::BusConnect();
    }
}
```

With those IDs in hand, you can decide what the node ought to do next.

### Sending Output Signals

When the **Delay** node wraps up, it calls `SignalOutput(outSlot)` to let the output slot know execution can move on.

![[The Delay node Out slot]]

Calling that function means you need the output slot ID to pass in. The sample below is from `Duration.cpp`.

```
const SlotId doneSlot = DurationProperty::GetDoneSlotId(this);
[...]
SignalOutput(doneSlot);
```

**Note**
Should your node connect to one or more buses over its lifetime, make sure it disconnects from them before exiting. Otherwise it could keep handling events it no longer ought to.

### Querying Inbound Data

The **Delay** node example carries the inbound data slots **Time**, **Loop**, and **Hold**.

![[Delay node inbound data slots]]

A node can read any Script Canvas property tagged with `ScriptCanvas_Property::Input` to carry out whatever processing it needs. You reach those properties through the helpers the code generator produces — `CountdownProperty::Get{PropertyName}(this);`. The source below lives at `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time\Countdown.cpp`.

```
m_countdownSeconds = CountdownProperty::GetTime(this);
m_looping = CountdownProperty::GetLoop(this);
m_holdTime = CountdownProperty::GetHold(this);
```

In many cases these properties can simply stay on the stack — there's no requirement to copy them into member variables. The **Delay** node, though, does cache the values in member variables.

### Sending Outbound Data

Plenty of nodes want to hand back a value or push data forward after computing something. In the **Delay** node, that role falls to the **Elapsed** slot, which outputs the elapsed time.

![[Delay node Elapsed slot]]

To emit the elapsed time, the node fetches the **Elapsed** slot's ID and then pushes a data value into it (`dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time\Countdown.cpp`).

```
const SlotId elapsedSlot = CountdownProperty::GetElapsedSlotId(this);
Datum o(Data::Type::Number(), Datum::eOriginality::Copy);
o.Set(m_elapsedTime);
if (auto* slot = GetSlot(elapsedSlot))
{
    PushOutput(o, *slot);
}
```

### Serializing "Hidden" Node Properties

There are situations where you want a node to serialize a property yet keep it off the node as a slot. That's exactly what the `Property` and `EditProperty` tags are for.

Apply the `Property` tag to serialize a property without ever surfacing it in the node's property grid. Since it isn't surfaced, users can't configure it.

The `EditProperty` tag serializes the property and also gives it an `EditContext`, which makes the property user-configurable from the node's property grid.

## Node Contracts

### Node Contracts

To decide which of a node's slots may join to which other slots, Script Canvas relies on contracts. Each contract carries validation rules that block runtime connections between configurations that don't belong together, and the Script Canvas editor leans on those same contracts to stop users from forming invalid operations.

Script Canvas comes with a built-in set of contracts that validate nodes reflected to the behavior context. When you author a custom node, you're free to create contracts or attach them straight onto slots.

Here's how a contract on a custom node looks, taken from the **Delay** node:

```
ScriptCanvas_In(ScriptCanvas_In::Name("In", "When signalled, execution is delayed at this node in accordance with the specified properties.")
                ScriptCanvas_In::Contracts({ DisallowReentrantExecutionContract }));
```

Here the **In** slot gets the `DisallowReentrantExecutionContract`, which keeps the node's **Out** slot from wiring straight back into its own **In** slot.

A slot can carry several contracts, and frequently does.

## Node Libraries

### Node Libraries

A gem usually keeps its nodes inside node libraries. Beyond helping register nodes with the Script Canvas Gem, these libraries also keep the nodes tidy within the Script Canvas editor's **Node Palette**.

The procedure below works through the Script Canvas Diagnostic Library Gem, a worked example of how to build gems that extend Script Canvas. You'll find its source files in `\dev\Gems\ScriptCanvasDiagnosticLibrary\Code\Source`.

**To create a node library for a gem for use with Script Canvas**

1. Declare your library. The `Debug.h` example below shows a library declaration from the Script Canvas Diagnostic Library Gem.

```
   struct Debug : public Library::LibraryDefinition
   {
       AZ_RTTI(Debug, "{3E28E41D-F4C9-4542-A08F-2B1F5DAA9509}", Library::LibraryDefinition);
       static void Reflect(AZ::ReflectContext*);
       static void InitNodeRegistry(NodeRegistry& nodeRegistry);
       static AZStd::vector<AZ::ComponentDescriptor*> GetComponentDescriptors();
   };
   ```

1. With the library declared, reflect it next. Here's how that looks in `Debug.cpp`.

```
   void Debug::Reflect(AZ::ReflectContext* reflection)
   {
       AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(reflection);
       if (serializeContext)
       {
           serializeContext->Class<Debug, Library::LibraryDefinition>()
               ->Version(1)
               ;
           AZ::EditContext* editContext = serializeContext->GetEditContext();
           if (editContext)
           {
               editContext->Class<Debug>("Debug", "")->
                   ClassElement(AZ::Edit::ClassElements::EditorData, "")->
                   Attribute(AZ::Edit::Attributes::Icon, "Editor/Icons/ScriptCanvas/Debug.png")
                   ;
           }
       }
   }
   ```

1. Register the library's nodes with the `InitNodeRegistry` and `AddNodeToRegistry` functions (`Debug.cpp`).

```
   void Debug::InitNodeRegistry(NodeRegistry& nodeRegistry)
   {
       Library::AddNodeToRegistry<Debug, Nodes::Debug::Log>(nodeRegistry);
   }
   AZStd::vector<AZ::ComponentDescriptor*> Debug::GetComponentDescriptors()
   {
       return AZStd::vector<AZ::ComponentDescriptor*>({
              Nodes::Debug::Log::CreateDescriptor()
        });
   }
   ```

1. Confirm that your library and its nodes get reflected inside your gem's `Reflect` function.

```
   ScriptCanvas::Libraries::Debug::Reflect(context);
   ```

1. Drop the following into your gem's `Init` function. This sample is from `ScriptCanvasDiagnosticSystemComponent.cpp`, and it matters because it injects your gem's nodes into the Script Canvas Gem's environment.

```
   AZ::EnvironmentVariable<ScriptCanvas::NodeRegistry> nodeRegistryVariable = AZ::Environment::FindVariable<ScriptCanvas::NodeRegistry>(ScriptCanvas::s_nodeRegistryName);
   if (nodeRegistryVariable)
   {
       ScriptCanvas::NodeRegistry& nodeRegistry = nodeRegistryVariable.Get();
       ScriptCanvas::Libraries::Debug::InitNodeRegistry(nodeRegistry);
   }
   ```

1. See that the library's descriptor gets registered inside your gem's module. The code below comes from `ScriptCanvasDiagnosticLibraryGem.cpp`.

```
   Module::Module()
       : AZ::Module()
   {
       m_descriptors.insert(m_descriptors.end(), {
           ScriptCanvasDiagnostics::SystemComponent::CreateDescriptor(),
       });
       AZStd::vector<AZ::ComponentDescriptor*> componentDescriptors(ScriptCanvas::Libraries::Debug::GetComponentDescriptors());
       m_descriptors.insert(m_descriptors.end(), componentDescriptors.begin(), componentDescriptors.end());
   }
   ```

## Script Canvas Editor Interface

### Script Canvas Editor Interface

The **Script Canvas** editor opens straight from Lumberyard Editor.

**To open the Script Canvas editor**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. Choose **File**, **New Script**, or drag a node out of the **Node Palette** and drop it onto the canvas.

![[Use the Script Canvas editor in Lumberyard to create connections for nodes.]]

The **Script Canvas** editor lets you do the following:

1. Through the menu bar, you can:
   + Create, save, and open scripts.
   + Cut, copy, or undo your actions.
   + Adjust the **Script Canvas** editor view.

1. Switch among scripts using the tabs.

1. Search for nodes within the **Node Palette**.

1. Drag a node from the **Node Palette** onto the canvas, or right-click the canvas to summon the menu.

1. Set parameter values directly on a node.

1. Drag from one node's input pin to another node's output pin; the line drawn becomes a connection between the two.

1. The **Variable Manager** lists the variables your script uses. There you can add or remove variables and assign their default values. Dragging a variable from the **Variable Manager** onto the script creates **Get**, **Set**, or **OnValueChanged** nodes.

1. Through the **Node Inspector**, you can review and change a selected node's properties.

### Additional Tools

A few more menus and tools round out the **Script Canvas** editor.

**Bookmarks**
Review and edit the bookmarks you've saved. Bookmarks let you stash locations on a script and then jump to them with keyboard shortcuts. See [Adding Bookmarks for Script Canvas](script-canvas-bookmarks.md) for more.

**Comments**
Drop free-floating text blocks onto the Script Canvas editor canvas. See [Commenting Nodes](script-canvas-block-commenting.md) for more.

## Editor Reference

### Editor Reference

Visual scripting in the Script Canvas editor is where you build graphs and reusable script functions. The topics that follow dig into every menu option and editor tool, plus the keyboard and mouse shortcuts worth knowing to work faster.

**Topics**
+ [Script Canvas Editor Shortcuts](script-canvas-shortcuts.md)
+ [Managing Script Canvas Variables](script-canvas-managing-variables.md)
+ [Working with Nodes](script-canvas-working-with-nodes.md)
+ [Script Canvas Functions](script-canvas-functions.md)

## Script Canvas Errors and Troubleshooting

### Script Canvas Errors and Troubleshooting

Script Canvas gives you a way to catch and report errors, which usually stem from invalid conditions.

For error management in C++, Script Canvas offers these macros:

```
#define SCRIPTCANVAS_NODE_DETECT_INFINITE_LOOP(node)
#define SCRIPTCANVAS_RETURN_IF_NOT_GRAPH_RECOVERABLE(graph)
#define SCRIPTCANVAS_HANDLE_ERROR(node)
#define SCRIPTCANVAS_REPORT_ERROR(node, ...)
#define SCRIPTCANVAS_RETURN_IF_ERROR_STATE(node)
```

Drop these into a graph's execution, and once one trips it stops any node carrying an error from running.

You're able to spot errors that crop up in a graph at run time and wire in an error handler to deal with them — a graceful way to cope when a graph hits an invalid condition.

Runtime execution errors get routed to the **Event Handler** node, which you can use to log them however you like or to act on them as needed.

Raising and handling errors inside a graph's own execution is also possible. The short example below shows how **Error** and **Error Handler** nodes might flag a problem in data validation, which helps you steer toward a fix that keeps the graph stable.

![[Example that notifies users of errors in data validation]]
