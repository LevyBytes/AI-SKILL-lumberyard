# UiParticleEmitterBus

<a id="source-setparticlecolorbrightnessvariation"></a> <a id="source-getparticlecolortintvariation"></a> <a id="source-setparticlecolortintvariation"></a> <a id="source-getparticlealpha"></a> <a id="source-setparticlealpha"></a>

Assigns, within the range [0,1], the spread in color brightness across emitted particles.

**Syntax**

```
void SetParticleColorBrightnessVariation(float brightnessVariation)
```

### GetParticleColorTintVariation

Gives back, within the range [0,1], the spread in color tint across emitted particles.

**Syntax**

```
float GetParticleColorTintVariation()
```

### SetParticleColorTintVariation

Assigns, within the range [0,1], the spread in color tint across emitted particles.

**Syntax**

```
void SetParticleColorTintVariation(float tintVariation)
```

### GetParticleAlpha

Gives back, within the range [0,1], the alpha of emitted particles.

**Syntax**

```
float GetParticleAlpha()
```

### SetParticleAlpha

Assigns, within the range [0,1], the alpha of emitted particles.

**Syntax**

```
void SetParticleAlpha(float particleAlpha)
```

Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
