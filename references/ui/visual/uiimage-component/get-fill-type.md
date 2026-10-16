# UIImageComponent: GetFillType, SetFillType, GetFillAmount, SetFillAmount, GetRadialFillStartAngle, SetRadialFillStartAngle

<a id="source-getfilltype"></a> <a id="source-setfilltype"></a> <a id="source-getfillamount"></a> <a id="source-setfillamount"></a> <a id="source-getradialfillstartangle"></a> <a id="source-setradialfillstartangle"></a>

Retrieves the image's **Fill Type**. The **Fill Type** controls how the image component gets filled.

**Syntax**

```
eUiFillType GetFillType()
```

The choices available for `eUiFillType` are listed here.

```
enum eUiFillType
    {
        eUiFillType_None,
        eUiFillType_Linear,
        eUiFillType_Radial,
        eUiFillType_RadialCorner,
        eUiFillType_RadialEdge
    };
```

### SetFillType

Assigns the image's **Fill Type**. The **Fill Type** controls how the image component gets filled.

**Syntax**

```
void SetFillType(eUiFillType fillType)
```

For the `eUiFillType` choices, refer to [GetFillType](get-fill-type.md).

### GetFillAmount

Retrieves the **Fill Amount**, a float ranging from zero to one. A value of `1.00` means the image is filled entirely, while `0.00` leaves none of it filled.

**Syntax**

```
float GetFillAmount()
```

### SetFillAmount

Assigns the **Fill Amount**.

**Syntax**

```
void SetFillAmount(float fillAmount)
```

### GetRadialFillStartAngle

Retrieves, in degrees measured clockwise, the angle at which the **Radial Fill** begins. At `0`, the start sits at the top center of the image.

**Syntax**

```
float GetRadialFillStartAngle()
```

### SetRadialFillStartAngle

Assigns the angle at which the **Radial Fill** begins.

**Syntax**

```
void SetRadialFillStartAngle(float radialFillStartAngle)
```


Prerequisites: [owning UIImageComponent context](ui-image-bus.md).
