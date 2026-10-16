# UiParticleEmitterBus

<a id="source-uiparticleemitterbus"></a> <a id="source-getisemitting"></a> <a id="source-setisemitting"></a> <a id="source-getisrandomseedfixed"></a> <a id="source-setisrandomseedfixed"></a> <a id="source-getrandomseed"></a> <a id="source-setrandomseed"></a> <a id="source-getisparticlepositionrelativetoemitter"></a> <a id="source-setisparticlepositionrelativetoemitter"></a>

Handles message servicing for the `UiParticleEmitterComponent`.

### GetIsEmitting

Gives back whether the emitter is presently emitting.

**Syntax**

```
bool GetIsEmittingColor()
```

### SetIsEmitting

Assigns whether the emitter is presently emitting.

**Syntax**

```
void SetIsEmitting(bool isEmitting)
```

### GetIsRandomSeedFixed

Gives back whether a fixed random seed drives the emitter.

**Syntax**

```
bool GetIsRandomSeedFixed()
```

### SetIsRandomSeedFixed

Assigns whether a fixed random seed drives the emitter.

**Syntax**

```
void SetRandomSeed(bool randomSeedFixed)
```

### GetRandomSeed

Gives back the random seed in use.

**Syntax**

```
int GetRandomSeed()
```

### SetRandomSeed

Assigns the random seed the emitter uses.

**Syntax**

```
void SetRandomSeed(int randomSeed)
```

### GetIsParticlePositionRelativeToEmitter

Gives back whether emitted particles travel relative to the emitter.

**Syntax**

```
bool GetIsParticlePositionRelativeToEmitter()
```

### SetIsParticlePositionRelativeToEmitter

Assigns whether emitted particles travel relative to the emitter.

**Syntax**

```
void SetIsParticlePositionRelativeToEmitter(bool relativeToEmitter)
```
