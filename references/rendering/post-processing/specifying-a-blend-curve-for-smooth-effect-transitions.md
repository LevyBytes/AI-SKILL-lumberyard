# Specifying a Blend Curve for Smooth Effect Transitions: Specifying a Blend Curve for Smooth Effect Transitions

<a id="source-specifying-a-blend-curve-for-smooth-effect-transitions"></a> <a id="source-specifying-a-blend-curve-for-smooth-effect-transitions-1"></a>

Smooth transitions between effects come from a blend curve, which you define with the `BlendIn` and `BlendOut` tags.

Below is a sample XML file in which the `BlendIn` and `BlendOut` tags have been added:

```
<PostEffectGroup priority="1" hold="1">
    <Effect name="SunShafts">
        <Param name="RaysAmount" floatValue="0.2"/>
    </Effect>
    <BlendIn curve="smooth">
        <Key time="0" value="0"/>
        <Key time="0.5" value="1"/>
    </BlendIn>
    <BlendOut curve="smooth">
        <Key time="0" value="1"/>
        <Key time="0.5" value="0"/>
    </BlendOut>
</PostEffectGroup>
```

**Priority**
Sets the degree to which these effects take precedence over lower-priority values.

**Hold**
Governs the timing of the `BlendIn` and `BlendOut` curves and whether the effect group ends up active or inactive.
**Valid values**:
`0` = Plays the `BlendOut` curve immediately after the `BlendIn` curve finishes playing; when the `BlendOut` curve plays, the effect group is disabled
 `1` = Plays the `BlendIn` curve; when the BlendIn curve plays, the effect group fully overrides lower priority values until the effect group is explicitly disabled

**Curve**
The curve types you can choose are smooth, linear, and step. Leaving the curve attribute unset makes it fall back to smooth. A curve accepts as many keyframes as you like.
Default curve value: smooth
Valid key time values: smooth, linear, step

**Key time**
Valid values: `0 – 1` (seconds)
