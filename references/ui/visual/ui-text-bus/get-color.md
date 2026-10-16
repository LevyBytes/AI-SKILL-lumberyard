# UiTextBus: UiTextBus, GetColor, GetFont, GetFontEffect, GetFontSize, GetHorizontalTextAlignment

<a id="source-uitextbus"></a> <a id="source-getcolor"></a> <a id="source-getfont"></a> <a id="source-getfonteffect"></a> <a id="source-getfontsize"></a> <a id="source-gethorizontaltextalignment"></a>

Handles message servicing for the `UiTextComponent`.

### GetColor

Gives back the color the text string is drawn in.

**Syntax**

```
AZ::Color GetColor()
```

### GetFont

Gives back the font's pathname.

**Syntax**

```
AZStd::string GetFont()
```

### GetFontEffect

Gives back the font effect.

**Syntax**

```
int GetFontEffect()
```

### GetFontSize

Gives back the font size in points.

**Syntax**

```
float GetFontSize()
```

### GetHorizontalTextAlignment

Gives back how the text is aligned horizontally.

**Syntax**

```
eUiHAlign GetHorizontalTextAlignment()
```

These are the choices for `eUiHAlign`.

```
enum eUiHAlign
    {
        eUiHAlign_Left,
        eUiHAlign_Center,
        eUiHAlign_Right
    };
```
