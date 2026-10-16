# MotionEvent Public Member Functions: MotionEvent, SetStartTime

<a id="source-motionevent"></a> <a id="source-setstarttime"></a>

Reach for the `MotionEvent` function to fire an event at one precise moment (a tick event) or across a given time range (a range event). The data the event emits can be supplied through pointers or datasets.

**Syntax**

```
MotionEvent (float timeValue, EventDataPtr &&data)
```

Creates a tick event and uses a data pointer.

****

| Parameter | Description |
| --- | --- |
| timeValue | The time value, in seconds, when the motion event should occur. |
| data | The values to emit when the event is triggered. |

**Syntax**

```
MotionEvent (float startTimeValue, float endTimeValue, EventDataPtr &&data)
```

Creates a ranged event and uses a data pointer.

****

| `Parameter` | Description |
| --- | --- |
| startTimeValue | The start time value, in seconds, when the motion event should start. |
| endTimeValue | The end time value, in seconds, when the motion event should end. When equal to the start time value, a start event is triggered, but no end event occurs. |
| data | The values to emit when the event is triggered. |

**Syntax**

```
MotionEvent (float timeValue, EventDataSet &&datas)
```

Creates a tick event and uses a dataset.

****

| Parameter | Description |
| --- | --- |
| timeValue | The time value, in seconds, when the motion event should occur. |
| datas | The values to emit when the event is triggered. |

**Syntax**

```
MotionEvent (float startTimeValue, float endTimeValue, EventDataSet &&datas)
```

Creates a ranged event and uses a dataset.

****

| `Parameter` | Description |
| --- | --- |
| startTimeValue | The start time value, in seconds, when the motion event should start. |
| endTimeValue | The end time value, in seconds, when the motion event should end. When equal to the start time value, a start event is triggered, but no end event occurs. |
| datas | The values to emit when the event is triggered. |

### SetStartTime

Sets the event's start time value, marking when the event ought to be processed.

**Syntax**

```
void SetStartTime (float timeValue)
```


Prerequisites: [owning MotionEvent Public Member Functions context](overview.md).
