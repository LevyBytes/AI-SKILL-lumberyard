# Writing Tests For Aztest, Profiling Testing And Debugging Game Projects, Texture Settings Editor

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Writing Tests for AzTest; Profiling, Testing, and Debugging Game Projects; Texture Settings Editor.

## Writing Tests for AzTest

### Writing Tests for AzTest

No game project can do without automated testing. Lumberyard supplies AzTest together with the AZ test scanner so you can automate it. The focus here is on authoring the tests themselves; for the build-and-run side covering unit and integration tests, refer to [Using AZ Test Scanner](testing-aztestscanner.md).

For unit and integration testing, both Lumberyard and AzTest build on the [GoogleTest] and [GoogleMock] frameworks. As you author tests, it is a good idea to keep the matching documentation on hand.

There are three parts to testing code with AzTest: set the module up for testing, author the tests, and establish global environments.

### Configuring Your Module for Testing

For a module or gem that already ships with Lumberyard, this configuration is already in place, so you can move past this step. The configuration is only required when you are bringing tests to modules, projects, or tools that are not part of Lumberyard.

Every module and library in Lumberyard has to be set up for Waf. Should configuring build modules in Waf be new to you, read [Adding a Build Module](waf-using-module.md) first.

**To configure your module for Waf**

1. Create a `.waf_files` content file that lists the files for the test. A separate `.waf_files` content file for test files keeps the test files from being compiled in normal builds. Your file name should make it clear that it contains only test files. Existing Lumberyard modules and gems use the naming convention `<module_name>_test.waf_files`.

A `.waf_files` file for a HelloWorld module is shown in the example below.

```
   {
   "none":
       {
           "Tests":
           [
               "HelloWorldTestMain.cpp"
           ]
       }
   }
   ```

Once the file exists, you have to point your module's `wscript` at it. Declaring that the file belongs solely to test builds means adding `test_all_file_list` into the `wscript` configuration, as the following example does.

```
   # HelloWorld wscript
   def build(bld):

bld.CryEngineModule(
           target    = 'HelloWorld',
           vs_filter = 'Engine',
           file_list = 'helloworld.waf_files',
           use       = ['AzCore'],

# Testing
           test_all_file_list = 'helloworld_test.waf_files'
   ```

1. Create a test hook for AZ Test Scanner. How you create a test hook depends on whether you want to build a dynamic library or an executable file. Static libraries are not currently supported for testing.
   +

**To create a test hook for a dynamic library**
Since a dynamic library does not expose its built-in tests, you have to publish a dedicated test function for the AZ test scanner. Publishing that function is done through a convenience macro AzTest supplies, placed in a test-only `*_test.waf_files` file, as shown next.

```
     // HelloWorldTestMain.cpp

#include <AzTest/AzTest.h>

AZ_UNIT_TEST_HOOK();  // Runs unit tests
     AZ_INTEG_TEST_HOOK(); // Runs integration tests
     ```

To understand how unit tests differ from integration tests, refer to [Creating Unit Tests and Integration Tests](#aztest-writing-tests-creating-unit-and-integration).
   +

**To create a test hook for an executable file**
Building an executable calls for publishing a test function and reworking the executable's main function so it runs tests rather than its usual program logic. That test function signals to the AZ test scanner that tests are present in the executable and that proceeding is safe.

Here is how to adjust your main function:

```
     // Main.cpp

#if defined(AZ_TESTS_ENABLED)
     #include <AzTest/AzTest.h>
     DECLARE_AZ_UNIT_TEST_MAIN()
     #endif

int main(int argc, char* argv[])
     {
     #if defined(AZ_TESTS_ENABLED)
         INVOKE_AZ_UNIT_TEST_MAIN();
     #endif

// Rest of your program

}
     ```
**Note**
Since `AZ_TESTS_ENABLED` is only defined within test builds, it makes a handy guard to wrap around test-only code.

1. If necessary, use the `use` parameter in the `wscript` file to link AzTest to the module.
**Note**
This step is usually unnecessary. For nearly every build module, gems included, Waf links AzTest into test builds automatically. The exception is the `LumberyardApp` build module, which is not linked for you. Building a Lumberyard app therefore means linking it by hand.

Just as with the `*_test.waf_files` files, AzTest belongs in a test build only. To express that during linking, add `test_all_use` into the `wscript` configuration, as the following example does.

```
   # HelloWorld wscript
   def build(bld):

bld.CryEngineModule(
           target    = 'HelloWorld',
           vs_filter = 'Engine',
           file_list = 'helloworld.waf_files',
           use       = ['AzCore'],

# Testing
           test_all_file_list = 'helloworld_test.waf_files',
           test_all_use       = ['AzTest'],
   ```

With those three steps complete, you are ready to produce a test build and run it through the AZ test scanner. Your `HelloWorld` library or executable will show up in the report, though it has no tests at this stage.

### Creating Tests

Once your module is set up for testing and the AZ test scanner can see it, you can begin authoring tests for it. The GoogleTest and GoogleMock documentation covers test authoring in depth. What follows highlights the traits that are particular to AzTest.

### Creating a Simple Example Test

With AzTest, your test files should include only `AzTest.h` rather than GoogleTest and GoogleMock directly, as shown here.

```
// HelloWorldTests.cpp

#include <AzTest/AzTest.h>
#include "HelloWorld.h"

TEST(HelloWorldTests, HelloWorld_ReturnsHelloWorld)
{
    // Call HelloWorld() and compare it to the expected C-string
    ASSERT_STREQ("Hello World!", HelloWorld());
}
```

### Creating Unit Tests and Integration Tests

Unit tests are meant to run on their own. They should succeed without leaning on Lumberyard's engine systems or any other assets. Integration tests, by contrast, run alongside the game engine and can reach the engine's systems and assets.

Keeping the two kinds of tests apart prevents surprise failures. Lumberyard achieves this separation by giving each kind its own hook. Mark each test as unit or integration, then call the AZ test scanner to match.

When a test needs no fixture, just swap the `TEST` macro for `INTEG_TEST`, as shown next.

```
// HelloWorldTests.cpp

#include <AzTest/AzTest.h>
#include "HelloWorld.h"

INTEG_TEST(HelloWorldTests, MessageOfTheDay_ReturnsCurrentMessageOfTheDay)
{
    // Call MessageOfTheDay() and compare it to the expected C-string
    // This is an integration test because MessageOfTheDay is stored in a database
    MessageDatabase messageDatabase = HelloWorld::GetTestMessageDatabase();
    ASSERT_STREQ("This is your message for the day!", messageDatabase.MessageOfTheDay());
}
```

When a test does use a fixture, prefix the fixture name with `Integ_` to mark it as integration-only, as shown next.

```
// HelloWorldTests.cpp

class Integ_MessageDatabaseTests : public ::testing::Test
{
protected:
    void SetUp() override
    {
        m_messageDatabase = HelloWorld::GetTestMessageDatabase();
    }

MessageDatabase m_messageDatabase;
}

TEST_F(Integ_MessageDatabaseTests, MessageOfTheDay_ReturnsCurrentMessageOfTheDay)
{
    ASSERT_STR("This is your message for the day!", messageDatabase.MessageOfTheDay());
}
```

**Note**
A single fixture cannot serve both unit and integration tests. When you want one fixture across both kinds, build a base fixture and derive a subclass for each test type.

### Using Global Environments

For testing a module, spinning up some global variables or mocks is frequently handy. Within Lumberyard that could mean standing up memory allocators or a test system environment. Because AzTest builds on top of what GoogleTest offers, the AzTest environments are what you must use.

Defining an AzTest global environment looks like this:

```
// HelloWorldTestMain.cpp

#include <AzTest/AzTest.h>

class HelloWorldEnvironment : public AZ::Test::ITestEnvironment
{
protected:
    void SetupEnvironment() override
    {
        // Environment setup here
    }
    void TeardownEnvironment() override
    {
        // Environment teardown here
    }
}
```

The environments are initialized through the test hooks introduced earlier. Because those macros are variadic, you can stand up as many environments as you need. The example below initializes the environment defined just above.

```
// HelloWorldTestMain.cpp

#include <AzTest/AzTest.h>

class HelloWorldEnvironment : public AZ::Test::ITestEnvironment
{
protected:
    void SetupEnvironment() override
    {
        // Environment setup here
    }
    void TeardownEnvironment() override
    {
        // Environment teardown here
    }
}

AZ_UNIT_TEST_HOOK(new HelloWorldEnvironment);
```

**Note**
The environment has to be dynamically allocated ahead of passing it to the macro, which leaves you in full command of how environments come to life at runtime.
Ordering matters as well. An environment listed earlier is set up sooner and torn down later — important whenever one global environment relies on another that is already standing.

## Profiling, Testing, and Debugging Game Projects

### Profiling, Testing, and Debugging Game Projects

For testing builds, measuring performance, and chasing down whatever problems come up, Lumberyard ships a range of dedicated tools.

**Topics**
+ [Profiler](profiler-intro.md)
+ [Using AZ Test Scanner](testing-aztestscanner.md)
+ [Writing Tests for AzTest](testing-aztest-writing-tests.md)
+ [Debugging Issues](debugging-intro.md)
+ [Tracking File Access](tracking-file-access.md)

## Texture Settings Editor

### Texture Settings Editor

The Texture Settings Editor lets you tune the texture settings of one image at a time. That comes in handy when you tailor images per platform, for instance PC versus Android. You can dial in things like the compression scheme, mipmap generation parameters, and alpha map combinations for a given image. Editing an image's texture settings causes the Texture Settings Editor to write out a `.imagesettings` file that stores what you set.

These image formats are supported by the Texture Settings Editor:
+ `.bmp`
+ `.gif`
+ `.jpg`
+ `.jpeg`
+ `.png`
+ `.tga`
+ `.tif`
+ `.tiff`

**Note**
Running the Texture Settings Editor depends on the [Image Processing](gems-system-gem-image-processing.md) gem, which ships enabled by default.

An older Resource Compiler (RC) `.exportsettings` file can also be opened by the Texture Settings Editor. As soon as you change anything in it, the editor removes that file and writes a fresh `.imagesettings` file instead. When Perforce is turned on, it keeps track of the new or changed files for you.

The Texture Settings Editor's default settings live in the `ImageBuilderDefaultPresets.settings` file, and you are free to alter that defaults file however you need.

**To modify the default settings**

1. Copy the `ImageBuilderDefaultPresets.settings` file.

1. Navigate to the `lumberyard_version/dev/game_project/Config/ImageBuilder/` directory.

1. Paste the copied file and rename it to `ImageBuilderPresets.settings`.

1. In a text editor, make your changes and save.

**Note**
The earlier `rc.ini` file, which held the predefined presets used to generate your game's textures, is superseded by this file. For moving your settings across from `rc.ini`, see [Migrate RC.ini Settings to the Texture Settings Editor](#migrate-settings-from-rc-texture-settings-editor).

**Topics**
+ [Using the Texture Settings Editor](#using-the-texture-settings-editor)
+ [Preview](#texture-editor-preview)
+ [Texture Presets](#texture-presets)
+ [Platform](#texture-platform-resolution)
+ [Mipmap Settings](#texture-mipmap-settings)
+ [Migrate RC.ini Settings to the Texture Settings Editor](#migrate-settings-from-rc-texture-settings-editor)

### Using the Texture Settings Editor

**To use the Texture Settings Editor**

1. From Lumberyard Editor, open **Tools**, **Asset Browser**.

1. Within the **Asset Browser**, browse to and pick a source file such as a `.tif` file.
![[Select and preview the source file in the Asset Browser.]]

A preview of the texture is available along with its file size and dimensions, and the drop-down menu lets you preview the texture through these channels:
   + **RGB**
   + **Alpha**
   + **RGBA**

1. For additional detail, expand the arrow icon and choose the texture file shown under the source file.
![[Select and preview the texture file in the Asset Browser.]]

These details about the texture are shown:
   + Compiled texture
   + File size
   + Resolution
   + Format
   + Mip count
   + Memory size
   + Color space
   + Image flag

1. Right-click the source file and pick **Edit Texture Settings** to launch the Texture Settings Editor.
![[Open the source file in the Texture Settings Editor.]]

1. Inside the Texture Settings Editor, the following are available to view:

1. **[Preview](#texture-editor-preview)** – Preview of the processed image with the current settings.

1. **[Texture Presets](#texture-presets)** – List of presets to choose.

1. **[Platform](#texture-platform-resolution)** – Specify the different resolution adjustments on different platforms.

1. **[Mipmap Settings](#texture-mipmap-settings)** – Allows the adjustment of mipmap generation.

1. Once you are done, choose **Apply** to commit the current properties. Doing so writes out a settings file called `imageName.imagesettings` beside the source file.
**Note**
Should a legacy `.exportsettings` file already be tied to the texture file, that legacy file gets deleted for you automatically.
Choose the **?** icon to bring up the texture documentation.

### Preview

The preview panel supports the following:

![[Open the texture file in the Texture Settings Editor.]]

1. Use the drop-down menu to view the texture across these channels:
   + **RGB** – Shows all three color channels together (this is the default).
   + **R** – Renders just the red channel as grayscale.
   + **G** – Renders just the green channel as grayscale.
   + **Alpha** – Renders just the alpha channel as grayscale.
   + **RGBA** – Shows the alpha blended against the background.

1. **Preview tiled** – Shows the texture laid out in a 2x2 tiled arrangement. Otherwise the texture appears at a fixed size by default.

1. Hold down these shortcuts to alter the texture preview:
   + **Shift** – Switches the preview into **RGBA** mode.
   + **Alt** – Switches the preview into **Alpha** mode.
   + **Space** – Brings up a pop up window showing the texture at its true output size.

1. Use the arrow icons to step through the various mipmap previews. The original output image is Mip `0`.

1. Use the refresh icon to update the preview. The drop-down menu lets you choose between:
   + **Always refresh preview** – Updates on its own each time you change something.
   + **Press to refresh preview** – Leaves refreshing up to you, on demand.

### Texture Presets

Within **Texture presets**, the following are available:

![[Set the texture presets for the file in the Texture Settings Editor.]]
+ **Active preset** – Open the drop-down menu to see which presets you can apply to a texture. The preview panel updates right away with the texture using the chosen preset's values, and the texture properties update too.
**Note**
A variety of presets is supported by the Texture Settings Editor, each defining the options applied when an image asset compiles. On opening, the editor reads the main settings and presets from this file under the game project folder:
`lumberyard_version\dev\game_project\Config\ImageBuilder\ImageBuilderPresets.settings`
When that file is absent, the editor falls back to the default settings in this file:
`lumberyard_version\dev\Gems\ImageProcessing\Code\Source\ImageBuilderDefaultPresets.settings`
+ Use the reset icon to return every texture property to the current preset's default values.
+ Use the info icon to pop up a window showing the current settings.
![[View the preset info for the texture in the Texture Settings Editor.]]
+ **Active file conventions** – Naming convention that the current preset setting supports. For more, see [Texture Map Types](mat-texture-types.md).
+ **Suppress spec reduction** – Normally, when Lumberyard Editor drops from high to low specification, textures shrink automatically so they fit into graphics card memory. Enabling this setting overrides every resolution-reduction setting, keeping the texture at its original size across all quality levels. Turning it on is advised for textures that contain text.

For more, see [Editor Settings](lumberyard-editor-menus.md#lumberyard-editor-menus-config-spec).

### Platform

Under **Platform**, the following can be set.

![[Set the platform settings in the Texture Settings Editor.]]

****

| Setting | Description |
| --- | --- |
| **Platform** | Lumberyard supports the following platforms: [[See the AWS documentation website for more details]] |
| **DownRes** | Specify the resolution for each platform.  You can specify the following values: [[See the AWS documentation website for more details]] |
| **Size** | Compiled texture resolution calculated according to the **DownRes** value. |
| Format | Compiled texture format on the platform. |

### Mipmap Settings

Under **Mipmap Settings**, the following can be set.

![[Set the Mipmap Settings in the Texture Settings Editor.]]

****

| Mipmap Settings | Description |
| --- | --- |
| **Enable** | Enable or disables mipmap generation for the current texture. |
| **Maintain Alpha Coverage** | Specifies if the manual adjustment of alpha channel mipmaps is allowed or not. |
| **Alpha Test Bias** | Mipmap's alpha will be multiplied with a scale based on alpha coverage.This value will be applied to the final results as an offset.You can only set this setting if Maintain Alpha Coverage is set. Valid values: `0` to `100` |
| **Pixel Sampling Type** | Specifies how the pixel is generated when sampling mipmaps. You can specify the following options: [[See the AWS documentation website for more details]] |
| **Filter Method** | Specifies the filter method used to process the mipmap. You can specify the following options: [[See the AWS documentation website for more details]] |

### Migrate RC.ini Settings to the Texture Settings Editor

Your default texture presets are kept by the Resource Compiler inside the `rc.ini` file. As of Lumberyard 1.18, the Texture Settings Editor relies on `ImageBuilderDefaultPresets.settings` in its place.

Carrying your settings over from the Resource Compiler to the Texture Settings Editor is something you have to do by hand.

**Example**
Inside `rc.ini`, the settings are grouped by preset, and each preset carries the format for every device. The `Albedo` preset, for example, is stored like this.

```
[Albedo]
pixelformat=BC1
pixelformat:es3=ETC2
pixelformat:ios=PVRTC4
maxtexturesize:es3=512
rgbweights=ciexyz
powof2=1
mipmaps=1
colorspace=sRGB,auto
filemasks=*_diff*
```
The `ImageBuilderDefaultPresets.settings` file uses a format Lumberyard is able to serialize.
The next example holds the PC `Albedo` preset, trimmed to just the parts matching the settings used in `rc.ini`. When you edit the PC `Albedo` preset, apply the same edit to the other platforms as well so the change reaches every platform.

```
<ObjectStream version="3">
...
    <Class name="AZStd::string" field="value1" value="pc" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
    ...
        <Class name="PresetSettings" field="value2" version="1" type="{935BCE3F-9E76-494E-9408-47C5937D7288}">
            <Class name="AZ::Uuid" field="UUID" value="{08A95286-ADB2-41E4-96EB-DB48F4726D6A}" type="{E152C105-A133-4D03-BBF8-3D4B2FBA3E2A}"/>
            <Class name="AZStd::string" field="Name" value="Albedo" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
            <Class name="unsigned int" field="RGB_Weight" value="2" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            <Class name="unsigned int" field="SourceColor" value="1" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            <Class name="unsigned int" field="DestColor" value="2" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            <Class name="AZStd::vector" field="FileMasks" type="{99DAD0BC-740E-5E82-826B-8FC7968CC02C}">
                <Class name="AZStd::string" field="element" value="_diff" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
            </Class>
            <Class name="AZStd::string" field="PixelFormat" value="BC1" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
            <Class name="bool" field="IsPowerOf2" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
            <Class name="AZStd::unique_ptr" field="MipMapSetting" type="{2CB9DED6-5513-5BB1-A4EC-8E92A591BB81}">
            <Class name="MipmapSettings" field="element" version="1" type="{9239618E-23A6-43C8-9B87-50528CBFA6FF}">
                <Class name="unsigned int" field="MipGenType" value="5" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
                <Class name="Color" field="BorderColor" value="0.0000000 0.0000000 0.0000000 0.0000000" type="{7894072A-9050-4F0F-901B-34B1A0D29417}"/>
                <Class name="unsigned int" field="StreamableMips" value="0" type="{43DA906B-7DEF-4CA8-9790-854106D3F983}"/>
            </Class>
        </Class>
...
```
