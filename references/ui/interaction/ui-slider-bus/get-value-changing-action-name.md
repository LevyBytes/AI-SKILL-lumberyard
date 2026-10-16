# UiSliderBus: GetValueChangingActionName, SetFillEntity, SetManipulatorEntity, SetMaxValue, SetMinValue, SetStepValue, SetTrackEntity, SetValue

<a id="source-getvaluechangingactionname"></a> <a id="source-setfillentity"></a> <a id="source-setmanipulatorentity"></a> <a id="source-setmaxvalue"></a> <a id="source-setminvalue"></a> <a id="source-setstepvalue"></a> <a id="source-settrackentity"></a> <a id="source-setvalue"></a>

Gives back the name of the action fired while the value is in the middle of changing.

**Syntax**

```
const AZStd::string& GetValueChangingActionName() 
```

### SetFillEntity

Assigns the fill element.

**Syntax**

```
void SetFillEntity(AZ::EntityId entityId)
```

### SetManipulatorEntity

Assigns the manipulator element.

**Syntax**

```
void SetManipulatorEntity(AZ::EntityId entityId) 
```

### SetMaxValue

Assigns the slider's maximum value.

**Syntax**

```
void SetMaxValue(float value)
```

### SetMinValue

Assigns the slider's minimum value.

**Syntax**

```
void SetMinValue(float value)
```

### SetStepValue

Assigns the smallest step permitted between values. Pass zero to lift the restriction.

**Syntax**

```
void SetStepValue(float step)
```

### SetTrackEntity

Assigns the track element.

**Syntax**

```
void SetTrackEntity(AZ::EntityId entityId)
```

### SetValue

Assigns the slider's value.

**Syntax**

```
void SetValue(float value)
```


Prerequisites: [owning section or bus context](get-fill-entity.md).
