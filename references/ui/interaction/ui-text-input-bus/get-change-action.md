# UiTextInputBus

<a id="source-uitextinputbus"></a> <a id="source-getchangeaction"></a> <a id="source-getcursorblinkinterval"></a> <a id="source-getendeditaction"></a> <a id="source-getenteraction"></a> <a id="source-getispasswordfield"></a> <a id="source-getmaxstringlength"></a> <a id="source-getplaceholdertextentity"></a> <a id="source-getreplacementcharacter"></a>

Handles message servicing for the `UiTextInputComponent`.

### GetChangeAction

Gives back the action fired once the text changes.

**Syntax**

```
const AZStd::string& GetChangeAction()
```

### GetCursorBlinkInterval

Gives back the text input's cursor blink interval.

**Syntax**

```
float GetCursorBlinkInterval()
```

### GetEndEditAction

Gives back the action fired once text editing wraps up.

**Syntax**

```
const AZStd::string& GetEndEditAction()
```

### GetEnterAction

Gives back the action fired once enter is pressed.

**Syntax**

```
const AZStd::string& GetEnterAction()
```

### GetIsPasswordField

Gives back whether the text input is set up as a password field.

**Syntax**

```
bool GetIsPasswordField()
```

### GetMaxStringLength

Gives back how many characters may be entered at most.

**Syntax**

```
int GetMaxStringLength()
```

### GetPlaceHolderTextEntity

Gives back the placeholder text element.

**Syntax**

```
AZ::EntityId GetPlaceHolderTextEntity()
```

### GetReplacementCharacter

Gives back the character used to mask password text.

**Syntax**

```
char GetReplacementCharacter()
```
