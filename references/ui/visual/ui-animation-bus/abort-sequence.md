# UiAnimationBus

<a id="source-uianimationbus"></a> <a id="source-abortsequence"></a> <a id="source-getsequenceplayingspeed"></a> <a id="source-getsequenceplayingtime"></a> <a id="source-issequenceplaying"></a> <a id="source-pausesequence"></a> <a id="source-resetsequence"></a> <a id="source-resumesequence"></a> <a id="source-setsequenceplayingspeed"></a>

The animation messages that the `UiCanvasComponent` handles.

### AbortSequence

Cancels the named sequence.

**Syntax**

```
void AbortSequence (const AZStd::string& sequenceName)
```

### GetSequencePlayingSpeed

Hands back the speed at which the named sequence is currently playing.

**Syntax**

```
float GetSequencePlayingSpeed(const AZStd::string& sequenceName)
```

### GetSequencePlayingTime

Hands back how far into playback the named sequence currently is.

**Syntax**

```
float GetSequencePlayingTime(const AZStd::string& sequenceName)
```

### IsSequencePlaying

Hands back true when the named sequence is playing; false otherwise.

**Syntax**

```
bool IsSequencePlaying(const AZStd::string& sequenceName)
```

### PauseSequence

Holds the named sequence.

**Syntax**

```
void PauseSequence (const AZStd::string& sequenceName)
```

### ResetSequence

Returns the named sequence to its starting point.

**Syntax**

```
void ResetSequence (const AZStd::string& sequenceName)
```

### ResumeSequence

Picks the named sequence back up from where it left off.

**Syntax**

```
void ResumeSequence (const AZStd::string& sequenceName)
```

### SetSequencePlayingSpeed

Defines the speed at which the named sequence plays.

**Syntax**

```
void SetSequencePlayingSpeed(const AZStd::string& sequenceName, float speed)
```
