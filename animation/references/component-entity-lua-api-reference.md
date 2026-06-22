# Component Entity Lua Api Reference (part 1)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Component Entity Lua API Reference

****

| --- |
| This documentation is preliminary and subject to change. |

The Lua API calls listed in this reference are for scripting Lumberyard's component entity system. For a walkthrough on writing Lua scripts in Lumberyard, see Writing Lua Scripts. For the Lua scripting functions that load and unload canvases within Lumberyard Editor, see the UI Lua Reference.

### BehaviorTreeComponentRequestBus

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

### NavigationComponentRequestBus

Requests handled by the navigation component.

### FindPathToEntity

Builds a pathfinding request to head toward the named entity.

**Syntax**

```
PathfindRequest::NavigationRequestId FindPathToEntity(AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | Request EntityId of the entity we want to navigate towards. |

**Returns:** A unique identifier to the pathfinding request.

**Return Type:** `PathfindRequest::NavigationRequestId`

**Default Return:** `PathfindResponse::kInvalidRequestId`

### Stop

Cancels every pathfinding operation for the given `requestId`. That ID confirms the request being cancelled is the one currently in progress. When the supplied `requestId` doesn't match the active request's ID, the stop command can be ignored without harm.

**Syntax**

```
void Stop(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request that is being cancelled. |

### NavigationComponentNotificationBus

Notifications dispatched by the Navigation component.

### OnSearchingForPath

Signals that the pathfinding request has gone to the navigation system.

**Syntax**

```
void OnSearchingForPath(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for the path that is being searched. |

### OnTraversalStarted

Signals that traversal for the given request has begun.

**Syntax**

```
void OnTraversalStarted(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal has started. |

### OnTraversalInProgress

Signals that traversal for the given request has begun.

**Syntax**

```
void OnTraversalInProgress(PathfindRequest::NavigationRequestId requestId, float distanceRemaining)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal is in progress. |
| distanceRemaining | float | The remaining distance in the current path. |

### OnTraversalComplete

Signals that traversal for the given request finished successfully.

**Syntax**

```
void OnTraversalComplete(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal has finished. |

### OnTraversalCancelled

Signals that traversal for the given request was cancelled before it could finish successfully.

**Syntax**

```
void OnTraversalCancelled(PathfindRequest::NavigationRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | PathfindRequest::NavigationRequestId | ID of the request for which traversal was cancelled. |

### NavigationSystemRequestBus

Requests handled by the navigation system component. At the moment it holds just the one function, `RayCast`.

### RayCast

Builds a pathfinding request to head toward the named entity.

**Syntax**

```
virtual NavRayCastResult RayCast(const AZ::Vector3& begin, const AZ::Vector3& direction, float maxDistance) { return NavRayCastResult() }
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| begin | Vector3 | The origin of the ray. |
| direction | Vector3 | The direction for the ray to travel. |
| maxDistance | float | The maximum distance the ray travels. |

**Returns:** A `NavRayCastResult`.

`NavRayCastResult` has the following structure.

****

| Parameter | Type | Description |
| --- | --- | --- |
| bool m_collision | Boolean | Returns true if there was a collision. The default is false. |
| m_position | Vector3 | The position of the hit in world space. The default is AZ::Vector3::CreateZero(). |
| m_meshId | NavigationMeshId | The mesh ID of the navigation mesh hit. This is callable from Lua script. The default is 0. |

### AttachmentComponentRequestBus

Messages handled by the `AttachmentComponent`. The `AttachmentComponent` lets one entity "stick" to a chosen bone on a target entity.

### Attach

Switch the attachment target. The entity drops away from whatever target it had before.

**Syntax**

```
void Attach(AZ::EntityId targetId, const char* targetBoneName, const AZ::Transform& offset)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| targetId | AZ::EntityId | Specifies the ID of the entity to attach to. |
| targetBoneName | char | Specifies the bone on the target entity to attach to. If the target bone is not found, then attach to the target entity's transform origin. |
| offset | AZ::Transform | The attachment's offset from the target. |

### Detach

Releases an entity from its target.

**Syntax**

```
void Detach()
```

### SetAttachmentOffset

Adjusts an entity's offset relative to its target.

**Syntax**

```
void SetAttachmentOffset(const AZ::Transform& offset)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| offset | AZ::Transform | The offset from the target. |

### AttachmentComponentNotificationBus

This EBus interface handles events raised by the `AttachmentComponent`. The `AttachmentComponent` lets one entity "stick" to a chosen bone on a target entity.

### OnAttached

The entity has attached to the target.

**Syntax**

```
void OnAttached(AZ::EntityId targetId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| targetId | AZ::EntityId | The target being attached to. |

### OnDetached

The entity is detaching from the target.

**Syntax**

```
void OnDetached(AZ::EntityId targetId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| targetId | AZ::EntityId | The target being detached from. |

### CharacterAnimationRequestBus

General character animation requests handled by the `CharacterAnimationManager` component.

### SetBlendParameter

Assigns a custom blend parameter.

**Syntax**

```
void SetBlendParameter(AZ::u32 blendParameter, float value)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| blendParameter | AZ::u32 | Corresponds to EMotionParamID. |
| value | float | The value to set. |

### SetAnimationDrivenMotion

Switches animation-driven root motion on or off.

**Syntax**

```
void SetAnimationDrivenMotion(bool useAnimDrivenMotion)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| useAnimDrivenMotion | bool | Specify true to enable animation-driven root motion; false to disable. |

### MannequinRequestsBus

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

### ClearTag

Removes the given tag from the action controller.

**Syntax**

```
void ClearTag(const char* tagName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tagName | char | The name of the tag to be cleared. |

### SetGroupTag

Applies a tag within the given group.

**Syntax**

```
void SetGroupTag(const char* groupName, const char* tagName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| groupName | char | The name of the group. |
| tagName | char | The name of the tag. |

### ClearGroup

Removes the tags belonging to the given group.

**Syntax**

```
void ClearGroup(const char* groupName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| groupName | char | The name of the group. |

### SetScopeContext

Assigns the scope context for the current animation controller.

**Syntax**

```
void SetScopeContext(const char* scopeContextName, const AZ::EntityId entityId, const char* animationDatabaseName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| scopeContextName | char | Name of the scope context that the animation database (.adb) file is to be attached to. |
| entityId | AZ::EntityId | Reference to an entity whose character instance will be bound to this scope context. |
| animationDatabaseName | char | The path to the animation database file. |

### ClearScopeContext

Removes the given scope context.

**Syntax**

```
void ClearScopeContext(const char* scopeContextName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| scopeContextName | char | Name of the scope context that is to be cleared. |

### StopRequest

Halts the actions tied to the given request.

**Syntax**

```
void StopRequest(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | Specifies the ID of the request for which actions should be stopped. |

### GetRequestStatus

Reads back the status of the given request

**Syntax**

```
IAction::EStatus GetRequestStatus(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request to retrieve status for. |

**Returns:** The status of the request.

**Return Type:** `IAction::EStatus`

**Default Return:** `IAction::EStatus::None`

### ForceFinishRequest

Compels the actions tied to the given request to wrap up.

**Syntax**

```
void ForceFinishRequest(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |

### SetRequestSpeedBias

Assigns the speed bias for the actions tied to the given request.

**Syntax**

```
void SetRequestSpeedBias(FragmentRequestId requestId, float speedBias)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The request ID. |
| speedBias | float | The speed bias for this animation |

### GetRequestSpeedBias

Reads back the speed bias for the actions tied to the given request

**Syntax**

```
float GetRequestSpeedBias(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |

**Returns:** The speed bias for the indicated request.

**Return Type:** `float`

**Default Return:** `-1`

### SetRequestAnimWeight

Assigns the animation weight for the actions tied to the given request.

**Syntax**

```
void SetRequestAnimWeight(FragmentRequestId requestId, float animWeight)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |
| animWeight | float | The weight for the animation. |

### GetRequestAnimWeight

Reads back the animation weight for the actions tied to the given request.

**Syntax**

```
float GetRequestAnimWeight(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |

**Returns:** The animation weight for the indicated request.

**Return Type:** `float`

**Default Return:** `-1`

### SimpleAnimationComponentRequestBus

Services offered by the Simple Animation component. This component delivers basic animation capability to the entity. Should the entity hold a mesh component to which a skinned mesh — a .chr or .cdf file — is attached, this component hands back a list of all the valid animations declared in the corresponding .chrparams file. It doesn't interact with Mannequin and is meant for lightweight environment or background animation.

### StartDefaultAnimations

Plays the default animations together with the default looping and speed values configured as part of the current component. Components can be set up with several layers each carrying defaults. The `StartDefaultAnimations` method kicks off playback for all of the component's default animations.

**Syntax**

```
SimpleAnimationComponentRequests::Result StartDefaultAnimations()
```

**Returns:** A `Result` indicating whether the animations were started successfully.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### StartAnimation

Begins playback of the animation on the given `animatedLayer.`

**Syntax**

```
SimpleAnimationComponentRequests::Result StartAnimation(const AnimatedLayer& animatedLayer)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| animatedLayer | AnimatedLayer | A layer configured with the animation that is to be played on it. |

**Returns:** A `Result` indicating whether the animation was started.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### StartAnimationByName

Plays whichever animation carries the given name.

**Syntax**

```
Result StartAnimationByName(const char* name, AnimatedLayer::LayerId layerId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| name | char | The name of the animation to play. |
| layerId | AnimatedLayer::LayerId | The layer in which to play the animation |

**Returns:** A `Result` indicating whether the animation was started.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### StopAllAnimations

Halts every animation playing across all layers.

**Syntax**

```
Result StopAllAnimations()
```

**Returns:** A `Result` indicating whether all animations were stopped.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure `

### StopAnimationsOnLayer

Halts whatever animation is currently playing on the given layer.

**Syntax**

```
Result StopAnimationsOnLayer(AnimatedLayer::LayerId layerId, float blendOutTime)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| layerId | AnimatedLayer::LayerId | Identifier for the layer that is to stop its animation (0 - AnimatedLayer::s_maxActiveAnimatedLayers) |
| blendOutTime | float | Time that the animations take to blend out. |

**Returns:** A `Result` indicating whether the animation on the indicated layer was stopped.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### SetPlaybackSpeed

Alters the playback speed of a given layer.

**Syntax**

```
Result SetPlaybackSpeed(AnimatedLayer::LayerId layerId, float playbackSpeed)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| layerId | AnimatedLayer::LayerId | Identifier for the layer whose speed should be changed. |
| playbackSpeed | float | The playback speed. |

**Returns:** A `Result` indicating whether the animation on the indicated layer was updated or not. A failure likely indicated that no animation is playing on the specified layer.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### SimpleAnimationComponentNotificationBus

This EBus interface handles events emitted by the simple animation component.

### OnAnimationStarted

Tells every listener that an animation has begun on a layer.

**Syntax**

```
void OnAnimationStarted(const AnimatedLayer& animatedLayer)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| animatedLayer | AnimatedLayer | Specifies the name and parameters of the animation that was started. |

### OnAnimationStopped

Tells every listener that an animation has stopped on the given layer

**Syntax**

```
void OnAnimationStopped(const AnimatedLayer::LayerId animatedLayer)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| animatedLayer | AnimatedLayer::LayerId | Specifies the name and parameters of the animation that was stopped. |

### AudioEnvironmentComponentRequestBus

Messages handled through this EBus interface are serviced by `AudioEnvironmentComponent` instances. In this context, "environment" denotes the effects this bus emits, chiefly its auxiliary ones. Consult `AudioEnvironmentComponent.cpp` for the specifics.

### SetAmount

Assigns an environment amount on the environment that's assigned by default.

**Syntax**

```
void SetAmount(float amount)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| amount | float | The amount for the environment. |

### SetEnvironmentAmount

Assigns an environment amount, naming an environment at run time (that is, from a script).

**Syntax**

```
void SetEnvironmentAmount(const char* environmentName,float amount)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| environmentName | char | The name of the environment. |
| amount | float | The amount for the environment. |

### AudioListenerComponentRequestBus

Messages handled through this EBus interface are serviced by `AudioListenerComponent` instances.

### SetRotationEntity

Names the entity whose rotation the audio listener follows.

**Syntax**

```
void SetRotationEntity(const AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | The ID of the entity. |
