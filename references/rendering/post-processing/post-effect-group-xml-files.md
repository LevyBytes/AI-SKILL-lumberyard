# Post Effect Group XML Files: Post Effect Group XML Files

<a id="source-post-effect-group-xml-files"></a> <a id="source-post-effect-group-xml-files-1"></a>

Launching Lumberyard Editor triggers an automatic load of the effect group at `lumberyard_version\dev\Engine\Libs\PostEffectGroups\Default.xml`. Every available effect, along with each parameter's default value, lives in that `Default.xml` file. Feel free to change those defaults and to copy sections out of `Default.xml` into your own custom effect groups.

**Example**

```
<PostEffectGroup priority="1" hold="1">
    <Effect name="Global">
        <Param name="User_Brightness" floatValue="0.5"/>
    </Effect>
</PostEffectGroup>
```

**Priority**
A non-negative integer that establishes ordering. Higher numbers win over lower ones. When several enabled effect groups share a priority value, whichever was enabled most recently takes precedence.
Default value: `0` (for Time of Day and Script Canvas nodes that set effects)
Valid values: `0 - 999`

**Hold**
Controls whether an effect persists until you turn it off deliberately.
Default value: `0`
Valid values: `0`=effect is disabled after blending is complete | `1`=effect remains enabled until explicitly disabled

For your own custom effect groups, add a directory called `\PostEffectGroups` beneath `/Engine/Libs`. The post effect group XML files can then be loaded from any valid path.
