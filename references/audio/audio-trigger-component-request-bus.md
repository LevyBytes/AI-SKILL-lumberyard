# AudioTriggerComponentRequestBus: AudioTriggerComponentRequestBus, Play, Stop, ExecuteTrigger, KillTrigger, KillAllTriggers, SetMovesWithEntity

<a id="source-audiotriggercomponentrequestbus"></a> <a id="source-play"></a> <a id="source-stop"></a> <a id="source-executetrigger"></a> <a id="source-killtrigger"></a> <a id="source-killalltriggers"></a> <a id="source-setmoveswithentity"></a>

Messages handled through this EBus interface are serviced by `AudioTriggerComponent` instances. The `AudioTriggerComponent` lets you run, halt, and steer ATL triggers. You can serialize the trigger's name with the component or spell the name out by hand at run time for scripting. An entity allows only one `AudioTriggerComponent`, yet the interface can fire several ATL triggers.

### Play

Runs the play trigger whenever the play trigger has been set.

**Syntax**

```
void Play()
```

### Stop

Runs the stop trigger when one is set; if not, it halts the play trigger.

**Syntax**

```
void Stop()
```

### ExecuteTrigger

Runs the given ATL trigger.

**Syntax**

```
void ExecuteTrigger(const char* triggerName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerName | char | Specifies the name of the trigger to execute. |

### KillTrigger

Ends the given ATL Trigger.

**Syntax**

```
void KillTrigger(const char* triggerName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerName | char | Specifies the name of the trigger to remove. |

### KillAllTriggers

Forces every trigger currently running on the proxy beneath to be removed.

**Syntax**

```
void KillAllTriggers()
```

### SetMovesWithEntity

States whether the trigger should move along as the entity moves.

**Syntax**

```
void SetMovesWithEntity(bool shouldTrackEntity)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| shouldTrackEntity | bool | Specify true to have the trigger track the entity. Specify false to have the trigger not track the entity. |
