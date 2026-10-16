# Adding Third\-Party Libraries

<a id="source-adding-third-party-libraries-waf-module-files-wscript-adding-ocean-wind-create-global-or-localized-wind-forces-with-physx-"></a> <a id="source-overview"></a> <a id="source-adding-third-party-libraries"></a> <a id="source-adding-third-party-libraries-1"></a> <a id="source-step-1-determine-the-location-of-the-third-party-library"></a> <a id="source-definition-file"></a> <a id="source-library-files"></a>

[Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md) are Lumberyard extensions you can switch on or off for any game project. That modularity pays off when you want to bring a third-party library into specific games: add the library to a new or existing gem, then enable that gem only for the projects you choose. Doing so confines the library to just the games that use the gem.

Bringing a third-party library into a gem involves these steps:

1. Pin down where the library's content files live—its include headers, static libraries, and/or shared libraries among them.

1. Write a definition file that describes the library.

1. Set up other gems or modules to use the library.

1. Run `lmbr_waf` configure to process the library definition files.

The example that follows walks these steps through adding a made-up third-party library to a gem. That library is a static library named "SuperLibrary" supporting both Windows and macOS, and the gem is named "MyGem".

### Step 1. Determine the Location of the Third-Party Library

Adding a third-party library to a gem means pointing at two locations: one for the library definition and one for the library contents.

### Definition File

The gem module looks for the third-party SDK `.json` definition file (here, `superlibrary.json`) inside a subdirectory called `3rdParty`. The gem directory layout below marks where the `lumberyard_version\dev\Gems\gem_name\3rdParty` directory sits.

```
+---\3rdParty
+---\Assets
+---\Code
|   +---wscript
+---\External
+---gem.json
```

### Library Files

Where the library code file goes isn't fixed, but a best practice is to tuck it inside the gem's directory structure under an `External\SDK_name` directory, like this:

`lumberyard_version\dev\Gems\gem_name\External\SDK_name`

The layout below shows the `External` directory holding the `SuperLibrary` directory within it.

```
+---\External
    +---\SuperLibrary
        +---\includes
             +---superlibrary.h
        +---\lib
             +---\win32
                 +----superlibrary.lib
             +---\osx
                 +----superlibrary.a
```
