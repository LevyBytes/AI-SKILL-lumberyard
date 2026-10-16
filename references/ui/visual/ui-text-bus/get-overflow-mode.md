# UiTextBus: GetOverflowMode, GetText, GetVerticalTextAlignment, GetWrapText, SetColor

<a id="source-getoverflowmode"></a> <a id="source-gettext"></a> <a id="source-getverticaltextalignment"></a> <a id="source-getwraptext"></a> <a id="source-setcolor"></a>

Gives back how the text handles overflow.

**Syntax**

```
eUiTextOverflowMode GetOverflowMode()
```

These are the choices for `eUiTextOverflowMode`.

```
enum eUiTextOverflowMode
    {
        eUiTextOverflowMode_OverflowText,
        eUiTextOverflowMode_ClipText
    };
```

### GetText

Gives back the text string the element is showing.

**Syntax**

```
AZStd::string GetText()
```

### GetVerticalTextAlignment

Gives back how the text is aligned vertically.

**Syntax**

```
eUiVAlign GetVerticalTextAlignment()
```

These are the choices for eUiVAlign.

```
enum eUiVAlign
    {
        eUiVAlign_Top,
        eUiVAlign_Center,
        eUiVAlign_Bottom
    };
```

### GetWrapText

Gives back whether the text wraps.

**Syntax**

```
eUiTextWrapTextSetting GetWrapText()
```

These are the choices for `eUiTextWrapTextSetting`.

```
enum eUiTextWrapTextSetting
    {
        eUiTextWrapTextSetting_NoWrap,
        eUiTextWrapTextSetting_Wrap
    };
```

### SetColor

Assigns the color the text string is drawn in.

**Syntax**

```
void SetColor(const AZ::Color& color)
```


Prerequisites: [owning command, object or section context](get-color.md).
