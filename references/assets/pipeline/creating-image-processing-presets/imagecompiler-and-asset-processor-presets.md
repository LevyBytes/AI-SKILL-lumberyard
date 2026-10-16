# Creating Image Processing Presets

<a id="source-creating-presets-with-assetprocessorplatformconfigini"></a>

```
const char* const defaultAwesomeSuffix    = "AwesomeImage";
```

**Example**

```
else if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "awesome"))
    {
        presetName = defaultAwesomeSuffix;
    }
```

You'd also add a definition of `AwesomeImage` to the `rc.ini` file.

**Example**

```
[AwesomeImage]
pixelformat=BC1
pixelformat:es3=ETC2
pixelformat:ios=PVRTC2
;pixelformat:es3=ASTC_4x4
;pixelformat:ios=ASTC_6x6
rgbweights=ciexyz
powof2=1
mipmaps=1
colorspace=sRGB,auto
;discardalpha=1
filemasks=*_awesome*
```

### Creating Presets with AssetProcessorPlatformConfig.ini

You can also add presets in the `AssetProcessorPlatformConfig.ini` file, which lives in the `lumberyard_version\dev` directory.

**Example**
The snippet below from `AssetProcessorPlatformConfig.ini` lays out two rules, both of which catch a file ending in `_awesome.tiff`. The image is processed once per matching rule, so here a single image would yield several results (assets).

```
...
[RC uitextures]
pattern=.*\.(bmp|gif|jpg|jpeg|tga|png)
params=/imagecompressor=CTSquish /streaming=0
lockSource=false
server=skip
...
```

```
...
[RC special images]
pattern=.*(_awesome)\.tif?
...
```

**To add image processing presets**

1. Using a text editor, open the `AssetProcessorPlatformConfig.ini` file from the `lumberyard_version\dev` directory.

1. Write in the lines of code that define your new preset.

1. Save the file and close it.


Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](creating-presets-with-image-compiler-cpp-and-rc-ini.md).
