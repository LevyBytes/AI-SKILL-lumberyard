# MotionEvent Public Member Functions

<a id="source-setendtime"></a> <a id="source-getstarttime"></a> <a id="source-getendtime"></a> <a id="source-getistickevent"></a> <a id="source-converttotickevent"></a> <a id="source-getissyncevent"></a> <a id="source-setissyncevent"></a> <a id="source-hashforsyncing"></a>

Sets the event's end time value, marking when the event ought to be processed.

**Syntax**

```
void SetEndTime (float timeValue)
```

### GetStartTime

Gets this event's start time value, marking when the event ought to run.

**Syntax**

```
float GetStartTime () const
```

### GetEndTime

Gets this event's end time value, marking when the event ought to stop.

**Syntax**

```
float GetEndTime () const
```

### GetIsTickEvent

Reports whether this is a tick event.

**Syntax**

```
bool GetIsTickEvent () const
```

### ConvertToTickEvent

Turns this event into a tick event.

**Syntax**

```
void ConvertToTickEvent ()
```

### GetIsSyncEvent

Reports whether this event is a sync event.

**Syntax**

```
bool GetIsSyncEvent () const
```

### SetIsSyncEvent

Sets whether this event is a sync event.

**Syntax**

```
void SetIsSyncEvent (bool newValue)
```

### HashForSyncing

Produces a hash on a motion's sync track.

**Syntax**

```
size_t HashForSyncing (bool isMirror) const
```

For the `MotionEvent` class source code, see `lumberyard_version\dev\Gems\EMotionFX\Code\EMotionFX\Source\MotionEvent.*`.


Prerequisites: [owning MotionEvent Public Member Functions context](overview.md).
