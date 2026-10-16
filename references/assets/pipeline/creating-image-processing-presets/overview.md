# Creating Image Processing Presets: Creating Image Processing Presets

<a id="source-creating-image-processing-presets"></a> <a id="source-creating-image-processing-presets-1"></a>

Lumberyard comes with a ready-made set of image processing presets. You apply one by adjusting your source image file names before adding them to your Lumberyard directory for processing. Based on the suffix appended to the file name, Asset Processor turns each into a `.dds` file with specific settings and drops it in the `lumberyard_version\dev\Cache` directory.

Presets can be defined two ways:

**(Recommended method) `ImageCompiler.cpp` and `rc.ini`**
The code that spots a file name suffix match, then points off to another file for the actual settings, lives in `ImageCompiler.cpp`. Those specific settings for the matched suffix are defined in the `rc.ini` file.

**`AssetProcessorPlatformConfig.ini`**
Patterns for file name suffixes are matched in the `AssetProcessorPlatformConfig.ini` file, which then calls functions that process the file according to its matches.

**Topics**
+ [Creating Presets with ImageCompiler.cpp and rc.ini](creating-presets-with-image-compiler-cpp-and-rc-ini.md)
+ [Creating Presets with AssetProcessorPlatformConfig.ini](imagecompiler-and-asset-processor-presets.md)
