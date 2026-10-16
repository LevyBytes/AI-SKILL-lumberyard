# MannequinRequestsBus: MannequinRequestsBus, QueueFragment, PauseAll, ResumeAll, SetTag

<a id="source-mannequinrequestsbus"></a> <a id="source-queuefragment"></a> <a id="source-pauseall"></a> <a id="source-resumeall"></a> <a id="source-settag"></a>

Services offered by the Mannequin component.

### QueueFragment

Places the given Mannequin fragment into the queue.

**Syntax**

```
FragmentRequestId QueueFragment(int priority, const char* fragmentName, const char* fragTags, bool isPersistent)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| priority | int | Specifies priority. A higher number means higher priority |
| fragmentName | char | Name of the fragment to be played. |
| fragTags | char | Fragment tags to be applied. |
| isPersistent | bool | Specifies persistence. |

**Returns:** A request ID that can be used to identify and make modifications to the request.

**Return Type:** `FragmentRequestId`

**Default Return:** `MannequinRequests::s_invalidRequestId`

### PauseAll

Pauses every action the current Mannequin component is handling

**Syntax**

```
void PauseAll()
```

### ResumeAll

Resumes every action the current Mannequin component is handling.

**Syntax**

```
void ResumeAll(IActionController::EResumeFlags resumeFlag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| resumeFlag | IActionController::EResumeFlags | Flag that indicates how the animations are to be resumed. See the EResumeFlags enum for possible values. |

```
enum EResumeFlags
    {
        ERF_RestartAnimations              = BIT(0),
        ERF_RestoreLoopingAnimationTime    = BIT(1),
        ERF_RestoreNonLoopingAnimationTime = BIT(2),
        ERF_Default = ERF_RestartAnimations | ERF_RestoreLoopingAnimationTime | ERF_RestoreNonLoopingAnimationTime
    };
```

### SetTag

Applies the given tag to the action controller.

**Syntax**

```
void SetTag(const char* tagName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tagName | char | The name of the tag to set. |
