# Using the Screen Fader Effect

<a id="source-using-the-screen-fader-effect-using-the-curve-editor-in-the-particle-editor-finding-the-texture-name-gameeffect-gem-"></a> <a id="source-overview"></a> <a id="source-using-the-screen-fader-effect"></a> <a id="source-using-the-screen-fader-effect-1"></a> <a id="source-parameters"></a>

The screen fader effect gives you control over every screen fade property, the fade's duration included, along with the color or texture the fade uses.

Multiple screen fader effects can be stacked; several screen faders render at the same time, ordered by post effect group priority. Screen fader effects don't blend their parameters across layers.

The example below shows how the screen fader effect is used inside an `.xml` file:

```
<PostEffectGroup priority="2" hold="1">
    <Effect name="ScreenFader">
        <Param name="Enable" floatValue="1.0"/>
        <Param name="FadeInTime" floatValue="2.5"/>
        <Param name="FadeOutTime" floatValue="1.0"/>
        <Param name="ScreenCoordinates" vec4Value="0.0,0.0,1.0,1.0"/>
        <Param name="FadeColor" vec4Value="0.2,0.7,0.7,0.5"/>
        <Param name="TextureName" stringValue="textures/StyleTown/_dev_Blue_Light.tif"/>
    </Effect>
</PostEffectGroup>
```

### Parameters

These are the parameters you can set:

**Enable**
Controls whether the ScreenFader runs for the post-processing effect group.
Valid values: `0` = Disable | `1` = Enable

**FadeInTime**
How long, in seconds, the screen fader takes to fade in once it's enabled.

**FadeOutTime**
How long, in seconds, the screen fader takes to fade out once it's disabled.

**ScreenCoordinates**
Sets the rectangle the screen fader renders into. Give the coordinates as (Left, Top, Right, Bottom). A fullscreen quad, for instance, is `(0.0, 0.0, 1.0, 1.0)`, while a quad covering half the screen is `(0.0, 0.0, 0.5, 1.0)`.
Valid values: `0.0 - 1.0`

**FadeColor**
Tints the quad by multiplying the color against the chosen texture. With no texture set, the quad renders as a flat color.

**TextureName**
Path of the texture the screen fader uses.
