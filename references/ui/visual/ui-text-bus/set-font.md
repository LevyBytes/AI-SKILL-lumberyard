# UiTextBus: SetFont, SetFontEffect, SetFontSize, SetHorizontalTextAlignment, SetOverflowMode, SetText, SetVerticalTextAlignment

<a id="source-setfont"></a> <a id="source-setfonteffect"></a> <a id="source-setfontsize"></a> <a id="source-sethorizontaltextalignment"></a> <a id="source-setoverflowmode"></a> <a id="source-settext"></a> <a id="source-setverticaltextalignment"></a>

Assigns the font's pathname.

**Syntax**

```
void SetFont(const AZStd::string& fontPath) 
```

### SetFontEffect

Assigns the font effect.

**Syntax**

```
void SetFontEffect(int effectIndex)
```

### SetFontSize

Assigns the font size in points.

**Syntax**

```
void SetFontSize(float size)
```

### SetHorizontalTextAlignment

Assigns how the text is aligned horizontally.

**Syntax**

```
void SetHorizontalTextAlignment(eUiHAlign alignment) 
```

For the `eUiHAlign` choices, refer to [GetHorizontalTextAlignment](get-color.md).

### SetOverflowMode

Assigns how the text handles overflow.

**Syntax**

```
void SetOverflowMode(eUiTextOverflowMode overflowMode) 
```

For the `eUiTextOverflowMode` choices, refer to [GetOverflowMode](get-overflow-mode.md).

### SetText

Assigns the text string the element shows.

**Syntax**

```
void SetText(const AZStd::string& text)
```

### SetVerticalTextAlignment

Assigns how the text is aligned vertically.

**Syntax**

```
void SetVerticalTextAlignment(eUiVAlign alignment) 
```

For the `eUiVAlign` choices, refer to [GetVerticalTextAlignment](get-overflow-mode.md).


Prerequisites: [owning command, object or section context](get-color.md).
