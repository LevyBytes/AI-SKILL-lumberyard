# SimpleStateComponentRequestBus

<a id="source-simplestatecomponentrequestbus"></a> <a id="source-setstate-1"></a> <a id="source-setstatebyindex"></a> <a id="source-settonextstate"></a> <a id="source-settopreviousstate"></a> <a id="source-settofirststate"></a> <a id="source-settolaststate"></a>

The messages handled by the Simple State component flow through this EBus interface. The Simple State component supplies a lightweight state machine. A state carries a name plus any number of entities, which switch on as the state is entered and switch off as it is exited.

### SetState

Makes the given state active

**Syntax**

```
void SetState(const char* stateName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| stateName | char | What the state is named. |

### SetStateByIndex

Activates a state by its 0-based index.

**Syntax**

```
void SetStateByIndex(AZ::u32 stateIndex)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| stateIndex | AZ::u32 | The state's 0-based index. |

### SetToNextState

Moves forward to the following state. Should the following state be null, the first state takes over.

**Syntax**

```
void SetToNextState()
```

### SetToPreviousState

Moves back to the preceding state. Should the preceding state be null, the final state takes over.

**Syntax**

```
void SetToPreviousState()
```

### SetToFirstState

Activates the first state.

**Syntax**

```
void SetToFirstState()
```

### SetToLastState

Activates the last state.

**Syntax**

```
void SetToLastState()
```
