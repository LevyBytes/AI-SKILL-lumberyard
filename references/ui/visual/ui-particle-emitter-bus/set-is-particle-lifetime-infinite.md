# UiParticleEmitterBus

<a id="source-setisparticlelifetimeinfinite"></a> <a id="source-getparticlelifetime"></a> <a id="source-setparticlelifetime"></a> <a id="source-getparticlelifetimevariation"></a> <a id="source-setparticlelifetimevariation"></a> <a id="source-getspritepathname"></a> <a id="source-setspritepathname"></a> <a id="source-getisspritesheetanimated"></a> <a id="source-uiparticleemittercomponent-part-2"></a>

Assigns whether emitted particles last indefinitely.

**Syntax**

```
void SetIsParticleLifetimeInfinite(bool infiniteLifetime)
```

### GetParticleLifetime

Gives back, in seconds, how long emitted particles last.

**Syntax**

```
float GetParticleLifetime()
```

### SetParticleLifetime

Assigns, in seconds, the starting lifetime of emitted particles.

**Syntax**

```
void SetParticleLifetime(float lifetime)
```

### GetParticleLifetimeVariation

Gives back how much the lifetime of emitted particles varies. A variation of 5 seconds, for instance, spans 5 seconds on either side of the chosen starting lifetime.

**Syntax**

```
float GetParticleLifetimeVariation()
```

### SetParticleLifetimeVariation

Assigns how much the lifetime of emitted particles varies. A variation of 5 seconds, for instance, spans 5 seconds on either side of the chosen starting lifetime.

**Syntax**

```
void SetPartcleLifetimeVariation(float lifetimeVariation)
```

### GetSpritePathname

Gives back where the image for the emitted particles is sourced from.

**Syntax**

```
AZStd::string GetSpritePathname()
```

### SetSpritePathname

Assigns where the image for the emitted particles is sourced from.

**Syntax**

```
void SetSpritePathname(AZStd::string spritePath) 
```

### GetIsSpriteSheetAnimated

Gives back whether each particle's sprite sheet cell index advances over time.



**Syntax**

```
bool GetIsSpriteSheetAnimated()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
