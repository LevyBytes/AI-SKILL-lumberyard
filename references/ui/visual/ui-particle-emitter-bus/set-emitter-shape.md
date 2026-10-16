# UiParticleEmitterBus

<a id="source-setemittershape"></a> <a id="source-getisemitonedge"></a> <a id="source-setisemitonedge"></a> <a id="source-getinsideemitdistance"></a> <a id="source-setinsideemitdistance"></a> <a id="source-getoutsideemitdistance"></a> <a id="source-setoutsideemitdistance"></a>

Assigns the emitter's current shape.

**Syntax**

```
void SetVariable(eUiEmitShape emitShape)
```

For the emitter shapes available, refer to `GetEmitterShape`.

### GetIsEmitOnEdge

Gives back whether particles spawn along the edge of the chosen shape.

**Syntax**

```
bool GetIsEmitOnEdge()
```

### SetIsEmitOnEdge

Assigns whether particles spawn along the edge of the chosen shape.

**Syntax**

```
void SetIsEmitOnEdge(bool emitOnEdge)
```

### GetInsideEmitDistance

Gives back how far inside the emitter shape's edge particles spawn.

**Syntax**

```
float GetInsideEmitDistance()
```

### SetInsideEmitDistance

Assigns how far inside the emitter shape's edge particles spawn.

**Syntax**

```
void SetInsideEmitDistance(float insideEmitDistance) 
```

### GetOutsideEmitDistance

Gives back how far outside the emitter shape's edge particles spawn.

**Syntax**

```
float GetOutsideEmitDistance()
```

### SetOutsideEmitDistance

Assigns how far outside the emitter shape's edge particles spawn.

**Syntax**

```
void SetOutsideEmitDistance(float outsideEmitDistance) 
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
