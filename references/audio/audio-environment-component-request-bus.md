# AudioEnvironmentComponentRequestBus: AudioEnvironmentComponentRequestBus, SetAmount, SetEnvironmentAmount

<a id="source-audioenvironmentcomponentrequestbus"></a> <a id="source-setamount"></a> <a id="source-setenvironmentamount"></a>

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
