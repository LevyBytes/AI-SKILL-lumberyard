# BehaviorTreeComponentRequestBus

<a id="source-behaviortreecomponentrequestbus"></a> <a id="source-startbehaviortree"></a> <a id="source-stopbehaviortree"></a> <a id="source-getvariablenamecrcs"></a> <a id="source-getvariablevalue"></a> <a id="source-setvariablevalue"></a>

Represents a request issued by someone using the current component.

### StartBehaviorTree

Launches an inactive behavior tree tied to the current entity.

**Syntax**

```
void BehaviorTreeComponent::StartBehaviorTree()
```

### StopBehaviorTree

Halts an active behavior tree tied to the current entity.

**Syntax**

```
void BehaviorTreeComponent::StopBehaviorTree()
```

### GetVariableNameCrcs

Fetches a list of cyclic redundancy check values corresponding to variable names.

**Syntax**

```
AZStd::vector<AZ::Crc32> GetVariableNameCrcs()
```

**Returns:** A list of the 32-bit cyclic redundancy check values for all variable names.

**Return Type:** `AZStd::vector`

**Default Return:** `s_defaultEmptyVariableIds`

### GetVariableValue

Fetches the value tied to the given variable name CRC-32 checksum.

**Syntax**

```
bool GetVariableValue(AZ::Crc32 variableNameCrc)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| variableNameCrc | AZ::Crc32 | The CRC-32 checksum for the variable name. |

**Returns:** `true` if successful; otherwise, false.

**Return Type:** `bool`

**Default Return:** `false`

### SetVariableValue

Assigns the value associated with a variable.

**Syntax**

```
void SetVariableValue(AZ::Crc32 variableNameCrc, bool newValue)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| variableNameCrc | AZ::Crc32 | The CRC-32 checksum for the variable name. |
| newValue | bool | The new value for the variable. |
