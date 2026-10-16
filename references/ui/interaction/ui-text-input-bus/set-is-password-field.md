# UiTextInputBus

<a id="source-setispasswordfield"></a> <a id="source-setmaxstringlength"></a> <a id="source-setplaceholdertextentity"></a> <a id="source-setreplacementcharacter"></a> <a id="source-settext"></a> <a id="source-settextcursorcolor"></a> <a id="source-settextentity"></a> <a id="source-settextselectioncolor"></a>

Assigns whether the text input is set up as a password field.

**Syntax**

```
void SetIsPasswordField(bool passwordField)
```

### SetMaxStringLength

Assigns how many characters may be entered at most.

**Syntax**

```
void SetMaxStringLength(int maxCharacters)
```

### SetPlaceHolderTextEntity

Assigns the placeholder text element.

**Syntax**

```
void SetPlaceHolderTextEntity(AZ::EntityId textEntity) 
```

### SetReplacementCharacter

Assigns the character used to mask password text.

**Syntax**

```
void SetReplacementCharacter(char replacementChar) 
```

### SetText

Assigns the text string the element shows or edits.

**Syntax**

```
void SetText(const AZStd::string& text)
```

### SetTextCursorColor

Assigns the color applied to the text cursor.

**Syntax**

```
void SetTextCursorColor(const AZ::Color& color) 
```

### SetTextEntity

Assigns the text element.

**Syntax**

```
void SetTextEntity(AZ::EntityId textEntity)
```

### SetTextSelectionColor

Assigns the color applied to the text background while it is selected.

**Syntax**

```
void SetTextSelectionColor(const AZ::Color& color) 
```


Prerequisites: [owning section or bus context](get-change-action.md).
