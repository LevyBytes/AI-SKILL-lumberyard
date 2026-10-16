# Waterfall Shader: Waterfall Shader, Shader Parameters, Shader Generation Parameters

<a id="source-waterfall-shader"></a> <a id="source-waterfall-shader-1"></a> <a id="source-shader-parameters-7"></a> <a id="source-shader-generation-parameters-6"></a>

The Waterfall shader is reserved for waterfalls and delivers layering, tiling, and motion effects.

### Shader Parameters

**Alpha blend multiplier**
Supplies a multiplier value for alpha blending.
Default value: 1

**Foam deform**
Warps the foam texture by a multiplier driven by the bump map texture. You must first enable the **Foam** shader generation parameter.
Default value: 0.025

**Foam multiplier**
Supplies a multiplier value for the foam texture. You must first enable the **Foam** shader generation parameter.
Default value: 1

**Fresnel bias**
The Fresnel bias.
Default value: 0.25

**Layer0 bump scale**
Scales the first layer's bump map texture.
Default value: 2

**Layer0 speed**
Sets how fast the first layer's texture rolls.
Default value: 1

**Layer0 tiling**
Sets the first layer's texture tiling amount.
Default value: 1

**Layer1 bump scale**
Scales the second layer's bump map texture.
Default value: 1

**Layer1 speed**
Sets how fast the second layer's texture rolls.
Default value: 2

**Layer1 tiling**
Sets the second layer's texture tiling amount.
Default value: 2

**Reflect amount**
Sets the reflection amount drawn from the environment map. You must first enable the **Environment map** shader generation parameter.
Default value:

**Refraction bump scale**
Scales the refraction effect taken from the bump map texture.
Default value: 0.01

**Sun multiplier**
Supplies a multiplier value for sun shading. You must first enable the **Sun shading** shader generation parameter.
Default value: 1

### Shader Generation Parameters

**Environment map**
Turns on use of an environment map as a separate texture.

**Sun shading**
Turns on sunlight shading effects.

**Foam**
Turns on foam rendering, drawing from the diffuse texture.
