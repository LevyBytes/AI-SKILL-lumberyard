# ParticleComponentRequestBus: ParticleComponentRequestBus, SetVisibility, Show, Hide, SetupEmitter

<a id="source-particlecomponentrequestbus"></a> <a id="source-setvisibility-1"></a> <a id="source-show-1"></a> <a id="source-hide-1"></a> <a id="source-setupemitter"></a>

Exposes the particle component for use.

### SetVisibility

Sets whether the particle component is shown.

**Syntax**

```
void SetVisibility(bool visible)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| visible | bool | Pass true to show the particle component; false to conceal it. |

### Show

Reveals the particle component.

**Syntax**

```
void Show()
```

### Hide

Conceals the particle component.

**Syntax**

```
void Hide()
```

### SetupEmitter

Configures an effect emitter using the given name and settings.

**Syntax**

```
void SetupEmitter(const AZStd::string& emitterName, const ParticleEmitterSettings& settings)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| emitterName | const AZStd::string& | What to name the emitter being configured. |
| settings | const ParticleEmitterSettings& | Holds the particle emitter settings. Further detail lives in ParticleComponent.cpp. |
