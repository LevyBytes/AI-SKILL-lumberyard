# Shader Cache and Generation: Packing the Shader Cache Manually, Build Platforms

<a id="source-packing-the-shader-cache-manually"></a> <a id="source-build-platforms"></a>

For more elaborate build pipelines, packing the shader cache by hand is an option.

**To pack the shader cache manually**

1. Run `ShaderCacheGen.exe` to build the shader cache so it's ready to pack later.

1. Zip every shader into a `ShaderCache.zip` file, then rename that file to `ShaderCache.pak`.

The `.pak` files differ by platform. The directory mapping below covers the PC platforms:

For the PC platform, copy data out of this directory:

```
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\D3D11\
```

into the destination directory below:

```
shaders\cache\D3D11\
```

Everything from the subfolders listed above should end up in `ShaderCache.pak`.

Only the `*.cfxb` and `*.cfib` files should end up in `ShadersBin.pak`.

`ShaderCacheStartup.pak` should contain the following files:

```
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\lookupdata.bin -> Shadercache\<platform>\lookupdata.bin
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGPShader\FixedPipelineEmu* -> Shadercache\<platform>\CGPShader\FixedPipelineEmu*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGPShader\Scaleform* -> Shadercache\<platform>\CGPShader\Scaleform*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGPShader\Stereo* -> Shadercache\<platform>\CGPShader\Stereo*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGVShader\FixedPipelineEmu* -> Shadercache\<platform>\CGVShader\FixedPipelineEmu*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGVShader\Scaleform* -> Shadercache\<platform>\CGVShader\Scaleform*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGVShader\Stereo* -> Shadercache\<platform>\CGVShader\Stereo*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\lookupdata.bin -> Shaders\Cache\<platform>\lookupdata.bin
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\Common.cfib -> Shaders\Cache\<platform>\Common.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\fallback.cfxb -> Shaders\Cache\<platform>\fallback.cfxb
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\fixedpipelineemu.cfxb -> Shaders\Cache\<platform>\fixedpipelineemu.cfxb
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXConstantDefs.cfib -> Shaders\Cache\<platform>\FXConstantDefs.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXSamplerDefs.cfib -> Shaders\Cache\<platform>\FXSamplerDefs.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXSetupEnvVars.cfib -> Shaders\Cache\<platform>\FXSetupEnvVars.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXStreamDefs.cfib -> Shaders\Cache\<platform>\FXStreamDefs.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\scaleform.cfxb -> Shaders\Cache\<platform>\scaleform.cfxb
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\stereo.cfxb -> Shaders\Cache\<platform>\stereo.cfxb
```

### Build Platforms

The build platform subfolders shown in the table below live in the `lumberyard_version\dev\Cache\your_game\platform\user\cache\shaders\` directory.

****

| Build Platform | Build Platform Subfolder |
| --- | --- |
| PC, DirectX 11 | \D3D11 |


Prerequisites: [owning Shader Cache and Generation context](shader-cache.md).
