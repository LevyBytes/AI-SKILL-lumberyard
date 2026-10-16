# Configuring the Asset Pipeline: RC recognizer examples and overlapping/exclusive rules, Common Problems

<a id="source-common-problems"></a>

The example below shows how `.tiff` files get processed.

```
[RC tif]
pattern=.*\\.tiff?
params=/imagecompressor=CTSquish /streaming=1
es3=/imagecompressor=CTSquish /streaming=0
ios=/imagecompressor=CTSquish /streaming=0
; Streaming = 1 splits files.
lockSource=true
```

What this example does:
+ It declares a `recognizer` named `tif` (since `[RC tif]` is the name).
+ The `pattern` captures every file matching the regex `.*\.tiff?`. Note the backslash is escaped here.
+ The `params` parameter supplies the default arguments for invoking `rc.exe`. Here, `.tiff` files compile into the `/imagecompressor=CTSquish /streaming=1` format.
+ Streaming is switched off for ES3 and iOS, overriding the default set in the `params` parameter.
+ `lockSource` is `true` to sidestep clashes with outside tools that first make a zero-byte file, idle for several seconds, and only then write the data.

This next example shows how `.tiff` files inside the `GoldenImages` subfolder get processed.

```
; Feature tests use the raw .tif files for the golden image comparison.
[RC goldenimages]
pattern=.*GoldenImages\\/.*\\.tif
params=copy
```

What this example does:
+ It declares a `recognizer` named `goldenimages` covering any `.tiff` file in the `GoldenImages` subfolder.
+ Because the `params` parameter is `copy`, each `.tiff` file in the `GoldenImages` subfolder is copied to the cache without processing.

**Notes**

Both RC sections above sit in the same file, which carries some important consequences:
+ When multiple rules match the same files, they all fire together rather than one excluding another. Two rules aimed at the same file both run. The rules in the two examples would, for instance, both hit a file named `\dev\SamplesProject\textures\GoldenImages\myfile.tif`. Together they would produce both a `.dds` compressed `myfile.tif` and a plain uncompressed `myfile.tif` copied into the cache.
+ To set up an exclusive subfolder rule, craft exclusion patterns using inverse regex selectors.

The example below lays out a rule set meant to apply only to `.png` files. The two rules are written so that each `.png` file falls under exactly one of them.

```
  ;Example: Use the specified parameters to process all .png files except those in the libs/ui folder.
  [RC png-normal]
  pattern=(?!.*libs\\/ui\\/).*\\.png
  params=/imagecompressor=CTSquish /streaming=0
  lockSource=true
```

```
  ;Example: Process all .png files in the libs/ui folder using linear color space.
  [RC png-ui]
  pattern=(.*libs\\/ui\\/).*\\.png
  params=/imagecompressor=CTSquish /streaming=0 /colorspace=linear,linear
  lockSource=true
```

For additional examples, look at the stock `\dev\AssetProcessorPlatformConfig.ini` file.

### Common Problems

While troubleshooting, watch out for these traps.
+ Failing to escape your regular expressions with two backslashes. Keep in mind that one slash is stripped when the `.ini` file is parsed.
+ Duplicating a rule yet leaving its name unchanged. The rule `[RC png]` carries the name `png`. These names go into an unordered hash, so a second section also named `png` overwrites the first in arbitrary order. That behavior is by design. You can exploit it, for example, to let your game's `.ini` override certain sections or to set `skip` and bypass them. Otherwise, when adding new rules, give each a distinct name. The exact name doesn't matter as long as it's unique, which counts all the more for named sections like `Exclude` and `ScanFolder`.
+ Missing that every matching recognizer applies, not just the first one.
+ Forgetting to start your regular expressions with `.*`. Out of the box, the input files you name are read as absolute paths. That's deliberate, since it lets you include or exclude files by absolute path when that's your intent. Prefix with `.*` whenever you'd rather work in relative paths.


Prerequisites: [owning Configuring the Asset Pipeline context](platforms-section.md), [coupled procedure, setup or caveats 180–219](rc-section.md).
