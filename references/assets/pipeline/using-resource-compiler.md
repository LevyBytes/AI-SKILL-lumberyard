# Using Resource Compiler: Using Resource Compiler

<a id="source-using-resource-compiler"></a> <a id="source-using-resource-compiler-1"></a>

Resource Compiler turns certain assets into a format Lumberyard can work with, then keeps the converted, game-ready results in a cache that mirrors your project directory. That cache sits in the `\lumberyard_version\dev\Cache` directory. Resource Compiler can also build PAK files.

Asset Processor calls on Resource Compiler to convert new or changed assets in your Lumberyard directory automatically. The Resource Compiler program, `rc.exe`, lives in the `\lumberyard_version\dev\Bin64vc141\rc` directory.

Resource Compiler converts the following file types.

**ABC**
Alembic files

**CGF**
Legacy geometry format

`I_CAF`
Legacy animation format

**TIF, BMP, JPG, PNG**
[Image files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring-image-processing.md)

**FBX**
Geometry (static mesh) only. Doesn't convert new EMotion FX characters or animations.

**Note**
Everything else, such as characters and animation, goes through the BuilderSDK system instead. For more information, see [Creating a Custom Asset Builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md).

You can tailor how resources get converted by editing the `AssetProcessorPlatformConfig.ini`. For more information, see [Configuring the Asset Pipeline](configuring-the-asset-pipeline/platforms-section.md).

The complete set of arguments available in `AssetProcessorPlatformConfig.ini` is at your disposal.

**To access a full list of arguments available for the `rc.exe` command line tool**

1. Open a command line.

1. Head to the `\lumberyard_version\dev\Bin64vc141\rc` directory.

1. Enter the following command:

```
   rc /help
```

To send the help text to a file, enter the following command:

```
   rc /help >file.txt
```
