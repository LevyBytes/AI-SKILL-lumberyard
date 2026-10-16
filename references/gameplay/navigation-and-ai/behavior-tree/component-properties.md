# Behavior Tree

<a id="source-behavior-tree"></a> <a id="source-behavior-tree-1"></a> <a id="source-behavior-tree-component-properties"></a> <a id="source-ebus-request-bus-interface-1"></a> <a id="source-startbehaviortree"></a> <a id="source-stopbehaviortree"></a> <a id="source-getvariablenamecrcs"></a> <a id="source-getvariablevalue"></a>

The **Behavior Tree** component loads and runs a behavior tree for the entity it's attached to.

### Behavior Tree Component Properties

The **Behavior Tree** component has the following properties:

**Behavior tree asset**
Pick an `XML` file that holds a behavior tree definition.

**Enabled initially**
When ticked, the behavior tree loads and activates together with the entity.

### EBus Request Bus Interface

Use the following request functions with the event bus (EBus) interface, `BehaviorTreeComponentRequestBus`, to communicate with other components of your game.

For more information about using the EBus interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### StartBehaviorTree

Starts an inactive behavior tree associated with this entity.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### StopBehaviorTree

Stops an active behavior tree associated with this entity.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetVariableNameCrcs

Gets a list of all `crc32s` of the variable names.

**Parameters**
None

**Return**
`AZStd::vector<AZ::Crc32>`

**Scriptable**
Yes

### GetVariableValue

Gets the value associated with a variable.

**Parameters**
`AZ::Crc32 variableNameCrc`

**Return**
`bool`

**Scriptable**
Yes
