# UiFaderBus: UiFaderBus, Fade, GetFadeValue, IsFading, SetFadeValue

<a id="source-uifaderbus"></a> <a id="source-fade"></a> <a id="source-getfadevalue"></a> <a id="source-isfading"></a> <a id="source-setfadevalue"></a>

Handles messages for the `UiFaderComponent`.

### Fade

Kicks off a fade animation.

**Syntax**

```
void Fade(float targetValue, float speed)
```

****

| Parameter | Description |
| --- | --- |
| targetValue | Where the fade should finish [0,1]. |
| speed | How fast the fade runs, as full fade amount per second; 0 makes it instant. |

### GetFadeValue

Hands back the fade value. It is a float from zero to one. One means no fade; zero means fully faded to invisible.

**Syntax**

```
float GetFadeValue()
```

### IsFading

Hands back whether a fade animation is underway.

**Syntax**

```
bool IsFading()
```

### SetFadeValue

Defines the fade value.

**Syntax**

```
void SetFadeValue(float fade)
```
