# Generating Mip Maps: Generating Mip Maps, Adjusting Alpha Test on Mip Maps

<a id="source-generating-mip-maps"></a> <a id="source-generating-mip-maps-1"></a> <a id="source-adjusting-alpha-test-on-mip-maps"></a>

A [mip map] set is a chain of optimized images built from one image, each dropping in resolution from the last by a power of two. Mip maps cut the time and compute it takes to render an image in a game. The lower-resolution levels come into play when the viewing distance is far enough that the missing detail goes unnoticed, while the higher-resolution levels cover objects near the camera that have to look sharp.

Switch on mip maps in Lumberyard and Resource Compiler builds six of them for that image automatically. The largest matches your image's original dimensions, and each step down is smaller by a power of two.

**Example**
Start with a 1024x1024 image and you'll get mip maps at 1024x1024, 512x512, 256x256, 128x128, 64x64, and 32x32.

**Example**
Start with a 4096x4096 image and you'll get mip maps at 4096x4096, 2048x2048, 1024x1024, 512x512, 256x256, and 128x128.

**Note**
Most stock presets already enable mip maps. Roll your own preset and you'll need to turn them on yourself.

When mip maps are off, the **MIP Control** tab shows **none (0)** beneath **Mip maps**.

**To enable mip maps for an image processing preset**

1. Using a text editor, open the `rc.ini` file from the `lumberyard_version\dev\Bin64vc141\rc` directory.

For more information, see [Creating Image Processing Presets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-creating-image-processing-presets.md).

1. Add `mipmaps=1` to the definition.
**Example**

```
   ...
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
   ...
```

To turn mip maps off, set `mipmaps=0`.

### Adjusting Alpha Test on Mip Maps

The Alpha Test value can be tuned per mip map from the **MIP Control** tab of the Resource Compiler image tool.

**To adjust Alpha Test for each mip map**

1. Per mip map, drag the sliders or type a number into the box.

1. Select **Maintain alphatest coverage** to preserve an object's shape and opacity at a distance, which matters for things like leaves on a tree. Leave this option off and, at the coarser mip levels, those leaves can lose their outline.
