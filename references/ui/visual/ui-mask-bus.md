# UiMaskBus

<a id="source-uimaskbus"></a> <a id="source-getdrawbehind"></a> <a id="source-getdrawinfront"></a> <a id="source-getismaskingenabled"></a> <a id="source-getusealphatest"></a> <a id="source-setdrawbehind"></a> <a id="source-setdrawinfront"></a> <a id="source-setismaskingenabled"></a> <a id="source-setusealphatest"></a>

Handles message servicing for the `UiMaskComponent`.

### GetDrawBehind

Gives back whether the mask renders behind the child elements.

**Syntax**

```
bool GetDrawBehind()
```

### GetDrawInFront

Gives back whether the mask renders ahead of the child elements.

**Syntax**

```
bool GetDrawInFront()
```

### GetIsMaskingEnabled

Gives back whether masking is turned on.

**Syntax**

```
bool GetIsMaskingEnabled()
```

### GetUseAlphaTest

Gives back whether the alpha channel of the mask visual's texture defines the mask.

**Syntax**

```
bool GetUseAlphaTest()
```

### SetDrawBehind

Assigns whether the mask renders behind the child elements.

**Syntax**

```
void SetDrawBehind(bool drawMaskVisualBehindChildren) 
```

### SetDrawInFront

Assigns whether the mask renders ahead of the child elements.

**Syntax**

```
void SetDrawInFront(bool drawMaskVisualInFrontOfChildren)
```

### SetIsMaskingEnabled

Assigns whether masking is turned on.

**Syntax**

```
void SetIsMaskingEnabled(bool enableMasking)
```

### SetUseAlphaTest

Assigns whether the alpha channel of the mask visual's texture defines the mask.

**Syntax**

```
void SetUseAlphaTest(bool useAlphaTest)
```
