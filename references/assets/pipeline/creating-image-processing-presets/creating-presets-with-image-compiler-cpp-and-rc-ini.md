# Creating Image Processing Presets: Creating Presets with ImageCompiler.cpp and rc.ini

<a id="source-creating-presets-with-imagecompilercpp-and-rcini"></a>

The snippet below comes from `ImageCompiler.cpp`, found in the `lumberyard_version\dev\Code\Tools\RC\ResourceCompilerImage` directory. Part of this code detects file names ending in `_bump` and then invokes the `presetName` function `defaultBump`, whose settings come from `NormalsFromDisplacement` (defined in `rc.ini`).

```
...
static string AutoselectPreset(const ConvertContext& CC, const uint32 width, const uint32 height, const bool hasAlpha)
{
    const char* const defaultColorchart = "ColorChart";
    const char* const defaultBump       = "NormalsFromDisplacement";
    const char* const defaultNormalmap  = "Normals";
...

    const string fileName = CC.config->GetAsString("overwritefilename", CC.sourceFileNameOnly, CC.sourceFileNameOnly);

    string presetName;

    if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "cch"))
    {
        presetName = defaultColorchart;
    }
    else if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "bump"))
    {
        presetName = defaultBump;
    }
    else if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "ddn"))
    {
        presetName = defaultNormalmap;
    }
...
```

Sitting in the `lumberyard_version\dev\Bin64vc141\rc` directory, the `rc.ini` file carries this setup information:
+ Asset presets for operating systems.
+ Image preset aliases (profile mapping from a legacy preset).
+ Image format settings, such as compression method, pixel format, and so on.
+ Mip map settings.
+ Naming convention presets: Image suffixes such as `_diff`, `spec/refl`, `_disp`, `_ddna`, `_ddn`, `_bump`, `cm/cubemap`, `detail`, and so on.

**Example**
This snippet from the `rc.ini` file defines `NormalsFromDisplacement`. It carries pixel formats per operating system, a maximum texture size, [mip map settings](../../../rendering/materials-and-textures/texture-settings-editor/texture-presets.md), colorspace, and the like.

```
...
; converts greyscale texture to normal map, normal map textures (signed BC5)
[NormalsFromDisplacement]
pixelformat=BC5s
;pixelformat:es3=ASTC_5x5
pixelformat:es3=EAC_RG11
;pixelformat:ios=PVRTC4
pixelformat:ios=EAC_RG11
maxtexturesize:es3=1024
maxtexturesize:ios=1024 
bumptype=1
powof2=1
mipnormalize=1
mipmaps=1
mipgentype=average
colorspace=linear,linear
filemasks=*_bump*
...
```

To add presets of your own, edit `ImageCompiler.cpp` and `rc.ini`.

**To add your own image processing presets**

1. Using a text editor, open `ImageCompiler.cpp` from the `lumberyard_version\dev\Code\Tools\RC\ResourceCompilerImage` directory.

1. Write in the lines of code that define your new preset.

1. Save `ImageCompiler.cpp` and close it.

1. Using a text editor, open `rc.ini` from the `lumberyard_version\dev\Bin64vc141\rc` directory.

1. Put in your new definition.

1. Fill in the settings for that new definition.

1. Save `rc.ini` and close it.

**Example**
Say you want a line of code that looks for file names ending in `_awesome`; you might drop the following into your `ImageCompiler.cpp`.


Prerequisites: [owning command, object or section context](overview.md).
