# UiSliderBus

<a id="source-uisliderbus"></a> <a id="source-getfillentity"></a> <a id="source-getmanipulatorentity"></a> <a id="source-getmaxvalue"></a> <a id="source-getminvalue"></a> <a id="source-getstepvalue"></a> <a id="source-gettrackentity"></a> <a id="source-getvalue"></a> <a id="source-getvaluechangedactionname"></a>

Handles message servicing for the `UiSliderComponent`.

### GetFillEntity

Gives back the fill element.

**Syntax**

```
AZ::EntityId GetFillEntity()
```

### GetManipulatorEntity

Gives back the entity ID of the manipulator element.

**Syntax**

```
AZ::EntityId GetManipulatorEntity()
```

### GetMaxValue

Gives back the slider's maximum value.

**Syntax**

```
float GetMaxValue()
```

### GetMinValue

Gives back the slider's minimum value.

**Syntax**

```
float GetMinValue()
```

### GetStepValue

Gives back the smallest step permitted between values. A value of zero lifts the restriction.

**Syntax**

```
float GetStepValue()
```

### GetTrackEntity

Gives back the track element.

**Syntax**

```
AZ::EntityId GetTrackEntity()
```

### GetValue

Gives back the slider's value.

**Syntax**

```
float GetValue()
```

### GetValueChangedActionName

Gives back the action fired once the value finishes changing.

**Syntax**

```
const AZStd::string& GetValueChangedActionName() 
```
