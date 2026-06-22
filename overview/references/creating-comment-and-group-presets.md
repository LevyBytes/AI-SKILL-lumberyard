# Creating Comment And Group Presets, Using Container Types Arrays And Maps, Script Canvas Tags For Az Code Generator, Dynamic Data Slots ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating Comment and Group Presets; Using Container Types \(Arrays and Maps\); Script Canvas Tags for AZ Code Generator; Dynamic Data Slots; Extendable Nodes.

## Creating Comment and Group Presets

### Creating Comment and Group Presets

Custom comment and node-group settings can be stored as presets so you can drop them in again whenever you like. Across a team, presets become a shared set of coloring and naming conventions that keep Script Canvas graphs clearer and more consistent.

### Customizing the Look of a Comment or Group

Before turning an existing node comment or node group into a preset, dial in its color and font through the **Background Color** and **Font Settings** options in **Node Inspector**.

![[Using Script Canvas Node Inspector to customize node comments and node groups.]]

Additional detail lives in [Customizing Groups](script-canvas-node-groups.md#script-canvas-node-groups-customizing).

### Creating and Using Presets

Within the Script Canvas editor you can spin up a preset from any node group or node comment you already have.

**To create a preset from a group or comment**

1. Right-click the group or comment and pick **Create Preset From**. The resulting preset retains the font settings and color of the source group or comment, but not its display text.
![[Creating a preset from an existing comment in Script Canvas.]]

1. When the **Set Preset Name** dialog box appears, type a name for the preset and click **OK**.
![[Naming a comment or group preset in Script Canvas.]]

1. To apply the preset you made, right-click the canvas, choose **Add Comment** or **Group**, and then select the preset comment or group you created.
![[Choosing a preset comment]]

### Configuring a Default Preset

Either a node group or a comment can have one preset designated as its default. That default group or comment gets produced whenever you do any of the following:
+ On the Script Canvas editor toolbar, click the new comment ![[New comment icon]] or new group ![[New group icon]] icon.
+ Press **Ctrl+Alt+M** to create a comment.
+ Press **Ctrl+Shift+G** to create a group.

**To configure a default preset**

1. In the Script Canvas editor, choose **Tools**, **Presets Editor**.

1. For **Construct Type,** choose **Comment** or **Node Group**.

1. Under **Is Default**, pick the preset you want as the default, then click **OK**.
![[Setting a preset as the default in the Script Canvas Presets Editor.]]

### Removing a Preset

Deleting presets is handled through the Script Canvas Presets Editor.

**To remove a preset**

1. In the Script Canvas editor, choose **Tools**, **Presets Editor**.

1. For **Construct Type,** choose **Comment** or **Node Group**.

1. Pick the preset you intend to delete.
![[Using the Presets Editor in Script Canvas to remove a comment preset.]]

1. Click **Remove**, then click **OK**.

### Notes
+ A preset can't be edited once it's set up. Instead, delete it through the **Presets Editor** and build it again.
+ Rebuilding a preset won't push your edits onto any comments or groups that were already created from the previous version.

## Using Container Types \(Arrays and Maps\)

### Using Container Types (Arrays and Maps)

Both arrays and maps are supported in Script Canvas.

### Arrays

An array reserves a dynamic, contiguous block of memory able to store values of a single type.

**To create an array variable**

1. In the **Variable Manager**, do one of the following:
   + Click **Create Variable**, then click **Array**.

or
   + In the **Variable Type** search box, type **Array**, then click **Array**.
![[Creating an array variable in Script Canvas.]]

1. Fill in the details for your array, then click **Create**.
![[Enter information to create your array.]]
   + For **Variable Name**, type the name of your array variable.
   + For **Container Type**, use **Array**.
   + For **Type**, pick the data type the array will hold.
   + (Optional) Selecting **Pin To Variable List** keeps the array handy at the top of the **Variable Manager** variable list. After that, clicking **Create Variable** shows the array there as **Array<*data_type*>** — convenient when the same type comes up again and again.
![[Array variable pinned to the variable list in Variable Manager.]]

### Array Pin Icons

A handful of nodes — **OnEntitiesSpawned** or **Get String Array**, for instance — hand back their data as arrays. On those nodes, the array data pins carry a square icon, and its color tells you the array's data type.

![[Array data pins color-coded by data type.]]

### Array Operation Nodes

Within the **Node Palette**, the **Containers** section collects nodes for adding, fetching, and removing array elements.

![[Container node operations.]]
+ **Add Element at End** – Appends an element to the back of the container.
+ **Clear All Elements** – Empties the container of every element.
+ **Erase** – Deletes whatever element sits at the given index or key.
+ **For Each** – Walks through every element of a container in turn.
+ **Get Element** – Hands back the element at the given index or key.
+ **Get First Element** – Hands back the container's first element.
+ **Get Last Element** – Hands back the container's last element.
+ **Get Size** – Reports how many elements the container holds.
+ **Insert** – Places an element into the container at the given index or key.
+ **Is Empty** – Reports whether the container has no elements.

Every container operation node carries an **In** pin and a **Source** pin.

All of them also expose an **Out** pin, with **For Each** as the exception: it instead fires an **Each** pin once per element in the container. **For Each** additionally provides a **Break** pin and a **Finished** pin. Signalling **Break** halts the loop. **Finished** fires either when every element has been visited or when **Break** has cut the iteration short.

![[For Each node connection pins.]]

#### Automatic Data Pin Typing

Pins on container operations adapt to context. A data input or output pin simply inherits the type of whatever pin it gets wired to.

**Example**
Below, the array holds the `string` type.

![[Connecting a Get container node to a container operation node.]]
Wiring the **Array<String>** pin into the **Source** pin of the **Add Element at End** node triggers these automatic adjustments:
+ The **Source** pin becomes the `string` type.
+ The **Add Element at End** node grows to add a **String** text box for entering a string value.
+ The pin icon and connecting lines recolor to match the data type in play — blue, in this example.
+ A **Container** pin shows up on the target node so output can be chained.

![[Example of automatic data pin typing.]]

#### Chaining Array Operation Nodes

Most array operation nodes expose a **Container** output pin, which lets you string multiple operations together on one array, as the next image shows.

![[Chained array operation nodes.]]

### Maps

A map stores key-value pairs. In the **Variable Manager**, a map is marked by a small split rectangular icon.

![[A map variable in the Script Canvas Variable Manager.]]

**To create a map variable**

1. In the **Variable Manager**, do one of the following:
   + Click **Create Variable**, then click **Map**.

or
   + In the **Variable Type** search box, type **Map**, then click **Map**.
![[Creating a map variable in Script Canvas.]]

1. Fill in the details for your map, then click **Create**.
![[Enter information to create a key-value pair map.]]
   + For **Variable Name**, type the name of your map variable.
   + For **Container Type**, use **Map**.
   + For **Key**, pick a data type for the key.
   + For **Value**, pick a data type for the value.
   + (Optional) Selecting **Pin To Variable List** keeps the map handy in the **Variable Manager** variable list. After that, clicking **Create Variable** lists the map as **Map<*key_data_type*,*value_data_type*>** — convenient when you reuse the same key-pair combination often.
![[A map variable pinned to the variable list in the Variable Manager.]]

### Map Pin Icons

Reach for **Get** or **Set** nodes to read values out of a map or change it. A map's data pins use square icons painted in two colors — one for the key's data type, the other for the value's.

![[Dual-color map data pin icons.]]

### Map Operation Nodes, Data Pin Typing, and Chaining

Maps share the very same container operation nodes that arrays use. Just like with arrays, the data pins pick up the data types of whichever map they connect to, as the following image shows.

![[Container operations for maps.]]

And as with arrays, a map offers a data output pin for chaining several operations on the same map.

![[Chained map operations.]]

## Script Canvas Tags for AZ Code Generator

### Script Canvas Tags for AZ Code Generator

Script Canvas ships an assortment of tags for AZ Code Generator to consume, all located in the source at `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\CodeGen\CodeGen.h`. Since the code itself documents each tag thoroughly, this guide concentrates on how you put them to use rather than describing every tag exhaustively.

To illustrate, the **Delay** node below exercises several different code generation features. Its source files sit in `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time`.

First up is `ScriptCanvas_Node`, found in `Countdown.h`. Placed on a node's class declaration, this tag emits the reflection the node requires.

```
ScriptCanvas_Node(Countdown,
    ScriptCanvas_Node::Name("Delay")
    ScriptCanvas_Node::Uuid("{FAEADF5A-F7D9-415A-A3E8-F534BD379B9A}")
    ScriptCanvas_Node::Description("Counts down time from a specified value.")
);
```

Although the class is named `Countdown` under the hood, the code declares **Delay** as the name shown in the Script Canvas editor. From the `ScriptCanvas_Node` tag, AZ Code Generator emits the following into `Countdown.generated.h`:

```
#define AZ_GENERATED_Countdown \
public: \
    AZ_COMPONENT(Countdown, "{FAEADF5A-F7D9-415A-A3E8-F534BD379B9A}", ScriptCanvas::Node ); \
    static void Reflect(AZ::ReflectContext* reflection); \
    void ConfigureSlots() override; \
    bool IsEntryPoint() const override; \
    using Node::GetInput; \
    friend struct CountdownProperty;
```

When you compile the project, `ScriptCanvas_Node` resolves like this in the `CodeGen.h` file:

```
define ScriptCanvas_Node(ClassName, ...) AZ_JOIN(AZ_GENERATED_, ClassName)
```

At compile time, the preprocessor locates `AZ_GENERATED_Countdown` inside `Countdown.generated.h` and swaps that macro out for the generated code.

### Generating the Node Topology

With the node declared, your next job is to lay out the node's topology. A range of tags can go into that topology, as the table below lists.

****

| **Tag** | **Description** |
| --- | --- |
| ScriptCanvas_In | Gives the node a named Input execution slot. |
| ScriptCanvas_Out | Gives the node a named Output execution slot. |
| ScriptCanvas_Property | Place this ahead of a class member variable you'd like Script Canvas to edit and script against. Out of the box it surfaces with both an Input and an Output slot, though the Input or Output attributes let you expose just one side. |
| ScriptCanvas_PropertyWithDefaults | Behaves like ScriptCanvas_Property, except it also supplies default values. |
| Property | Serializes a property to the serialization context when that property needn't be editable or serve as input. See [Serializing "Hidden" Node Properties](script-canvas-custom-nodes-implementing-behavior.md#script-canvas-custom-nodes-serializing-hidden-properties) for more. |
| EditProperty | Serializes a property and, on top of that, gives it an EditContext where EditContext attributes apply. See [Serializing "Hidden" Node Properties](script-canvas-custom-nodes-implementing-behavior.md#script-canvas-custom-nodes-serializing-hidden-properties) for more. |

Every one of these tags exposes attributes you can configure. The `Countdown.h` (**Delay**) node, for example, defines this topology:

```
// Inputs
ScriptCanvas_In(ScriptCanvas_In::Name("In", "When signalled, execution is delayed at this node according to the specified properties.")
                ScriptCanvas_In::Contracts({ DisallowReentrantExecutionContract }));
ScriptCanvas_In(ScriptCanvas_In::Name("Reset", "Resets the delay.")
                ScriptCanvas_In::Contracts({ DisallowReentrantExecutionContract }));
// Outputs
ScriptCanvas_Out(ScriptCanvas_Out::Name("Out", "Signalled when the delay reaches zero."));
// Data
ScriptCanvas_Property(float,
    ScriptCanvas_Property::Name("Time", "Amount of time to delay, in seconds")
    ScriptCanvas_Property::Input);
ScriptCanvas_Property(bool,
    ScriptCanvas_Property::Name("Loop", "If true, the delay will restart after triggering the Out slot") ScriptCanvas_Property::ChangeNotify(AZ::Edit::PropertyRefreshLevels::EntireTree)
    ScriptCanvas_Property::Input);
ScriptCanvas_Property(float,
    ScriptCanvas_Property::Name("Hold", "Amount of time to wait before restarting, in seconds") ScriptCanvas_Property::Visibility(&Countdown::ShowHoldTime)
    ScriptCanvas_Property::Input);
ScriptCanvas_Property(float,
    ScriptCanvas_Property::Name("Elapsed", "The amount of time that has elapsed since the delay began.") ScriptCanvas_Property::Visibility(false)
    ScriptCanvas_Property::Output
    ScriptCanvas_Property::OutputStorageSpec
);
```

Over in the **Script Canvas** editor, the node surfaces the **Time**, **Loop**, **Hold**, and **Elapsed** properties just defined:

![[Properties on the Delay node]]

## Dynamic Data Slots

### Dynamic Data Slots

Some nodes need to accept more than one input type — the **Lerp Between** node, for instance, works with both numbers and vector objects. Rather than multiply the node count, you can reach for dynamic data slots, which let one node cope with several data types while still letting you restrict which types may connect.

Adding a `DynamicDataSlot` to any node is a matter of applying the `ScriptCanvas_DynamicDataSlot` tag, as the next example demonstrates.

```
ScriptCanvas_DynamicDataSlot(ScriptCanvas::DynamicDataType::Value,
                             ScriptCanvas::ConnectionType::Output,
                             ScriptCanvas_DynamicDataSlot::Name("Step", "The value of the current step of the lerp.")
                             ScriptCanvas_DynamicDataSlot::DynamicGroup("LerpGroup")
                             ScriptCanvas_DynamicDataSlot::RestrictedTypeContractTag({ Data::Type::Number(), Data::Type::Vector2(), Data::Type::Vector3(), Data::Type::Vector4() })
                            )
```

These are the code gen attributes that come with the `ScriptCanvas_DynamicDataSlot` tag:

****

| Attribute | Description |
| --- | --- |
| DynamicDataType | Lets you name a macro category of dynamic typing information. The supported values for DynamicDataType are: [[See the AWS documentation website for more details]] |
| DynamicGroup | Ties a set of dynamically typed slots together, so that once any one slot takes a type, every slot in the group adopts it too. Handy when passthrough values or operands all need to land on a single common type. |
| RestrictedTypeContractTag | Limits which data types the dynamically typed slot will take. Its argument is a list of the data types that are allowed. |

### Important Notes about Groups

As far as contract restrictions go, the slots in a group behave as one unit. The moment one slot disallows a type, none of the slots in that group will accept it either. That happens because connection types propagate across every member of a group and across every group joined to it. The same holds for dynamic data slots wired directly to one another, as well as any connected dynamic data slots that aren't grouped.

### Chained Dynamic Types

Connect two dynamic types and the receiving slot inherits both the data type and the restrictions of the slot feeding it.

**Example**

![[Create a dynamically chained node.]]

Much like dynamic groups, any two dynamically typed nodes that get linked end up sharing the same restrictions — node-group restrictions included. Beyond that, the slots stay as unrestricted as they can; until some display type pins a type onto a set of dynamically typed slots, those slots stay untyped.

### Adding Dynamic Data Slots Programmatically

Dynamic slots can also be added in code. Describe the slot with `DynamicDataSlotConfiguration`, then hand it to the generic `AddSlot` method, as shown below.

```
SlotId MyNode::AddDynamicSlot(AZStd::string_view name, AZStd::string_view toolTip, ConnectionType connectionType)
{
    DynamicDataSlotConfiguration slotConfiguration;

// Generic Slot Configuration
    slotConfiguration.m_name = name;
    slotConfiguration.m_toolTip = toolTip;
    slotConfiguration.SetConnectionType(connectionType);
    slotConfiguration.m_addUniqueSlotByNameAndType = false;

// Contract Descs provides a list of contracts that must be satisfied for a connection to be accepted to this slot.
    //slotConfiguration.m_contractDescs.push_back(TypeRestriction);

// DynamicDataSlot Specific Configurations
    slotConfiguration.m_dynamicGroup = "DynamicDataGroup";
    slotConfiguration.m_dynamicDataType = DynamicDataType::Value;
    ////

return AddSlot(slotConfiguration);
}
```

For background on `DynamicGroup` and `DynamicDataType`, consult the `ScriptCanvas_DynamicDataSlot` attributes table presented earlier in this topic.

## Extendable Nodes

### Extendable Nodes

A few nodes — the math operators among them — need to handle a parameter list of arbitrary length. So that this works without bloating into an enormous node, extendable slots let a user tack on as many slots as the situation demands.

An extendable node interface looks like the following code.

```
// Reports whether the given node permits the named SlotId to be detached.
// This should return false, unless the slot was added dynamically through the extender system.
virtual bool CanDeleteSlot(const SlotId& slotId) const;

virtual bool IsNodeExtendable() const;
virtual int GetNumberOfExtensions() const;

// At display time, the extendable configuration will be enumerated on for display purposes within GraphCanvas.
// This should return the configuration that provides details about the information necessary to display and operate
// the ExtenderSlot from graph canvas.
virtual ExtendableSlotConfiguration GetExtensionConfiguration(int extensionCount) const;

// Signals to the node to add a slot for the specific extension. Should return the SlotId of that slot that was added
// for the specific ExtensionId.
virtual SlotId HandleExtension(AZ::Crc32 extensionId);
```

Configuring an extendable slot is done as the next code sample shows.

```
struct ExtendableSlotConfiguration
{
public:
    AZ_TYPE_INFO(ExtendableSlotConfiguration, "{3EA2D6DB-1B8F-451B-A6CE-D5779E56F4A8}");
    AZ_CLASS_ALLOCATOR(ExtendableSlotConfiguration, AZ::SystemAllocator, 0);

ExtendableSlotConfiguration() = default;
    ~ExtendableSlotConfiguration() = default;

// The name and tooltip to appear on the corresponding GraphCanvas ExtenderSlot.
    AZStd::string m_name;
    AZStd::string m_tooltip;

// How to group the ExtenderSlot visually on the node.
    AZStd::string m_displayGroup;

// The ExtensionId used to identifier the individual ExtenderSlots on a node from one another in the case of
    // multiple ExtenderIds.
    AZ::Crc32     m_identifier;

// Controls whether the GraphCanvas ExtenderSlot appears as an input pin or an output pin.
    ConnectionType m_connectionType = ConnectionType::Unknown;
};
```
