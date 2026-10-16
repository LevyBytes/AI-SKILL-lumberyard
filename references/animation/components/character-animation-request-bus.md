# CharacterAnimationRequestBus: CharacterAnimationRequestBus, SetBlendParameter, SetAnimationDrivenMotion

<a id="source-characteranimationrequestbus"></a> <a id="source-setblendparameter"></a> <a id="source-setanimationdrivenmotion"></a>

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
