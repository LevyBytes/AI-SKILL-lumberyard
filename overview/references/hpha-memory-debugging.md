# Hpha Memory Debugging, Overrun Detection, Modifying Project Settings For Mobile Device Games

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: HPHA Memory Debugging; Overrun Detection; Modifying Project Settings for Mobile Device Games.

## HPHA Memory Debugging

### HPHA Memory Debugging

Starting with Lumberyard 1.16, the HPHA memory allocator ships with debugging features that surface and trace the kinds of memory bugs that show up most often.

### Enabling HPHA Memory Debugging

These features ship turned off by default so that performance is not affected.

**To enable HPHA memory debugging**

1. Inside the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\HphaSchema.cpp` file, remove the comment markers from this line:

```
   #define DEBUG_ALLOCATOR
   ```

1. Save the file.

1. Build in debug mode. See [Building Lumberyard projects](game-build-intro.md) for the full procedure.

### Characteristics and Limitations

The HPHA debugger is a tool for locating memory problems rather than a guarantee that none remain — some limitations apply. Keep these points in mind while you rely on its debugging features:
+ Allocations have to pass through the HPHA allocator for the debugger to see them. Anything handed out by a different allocator, such as a `PoolAllocator`, falls outside HPHA memory debugging.
+ When a memory problem is found, most of the HPHA features raise an assert. Where it can, the debugger emits a stack trace pointing at the site of the allocation. That trace goes to the debugger output instead of the log, which lets Visual Studio pick it up. As a result you can double-click the trace and jump straight to the matching file and line.
+ A few classes of memory problem are not yet covered by the HPHA debugger:
  + Buffer underflows.
  + Overflows that land "far" out. Lumberyard watches for changes within 16 bytes past the memory block when checking for overflows. An overflow that writes at byte 17 slips past detection.
+ Rather than tearing down objects on exit, Lumberyard shuts down by ending the application outright. Since it leans on the operating system to reclaim memory, it has no way to catch problems tied to shutdown or to object destruction. The recommended path for reproducing, isolating, and debugging that category of bug is unit tests.

### How Memory Debugging Works

Certain debugging features catch problems at the moment an allocation is freed, while others catch them when the HPHA allocator itself is torn down. The mechanism is a set of debug records held for every allocation. On each request or return of memory, the debugger checks that allocation or deallocation against the records. Where it spots anomalies, it enforces its rules through asserts. The sections that follow walk through which asserts fire for each kind of memory operation.

### Allocations

On a memory allocation, the debugger does the following:
+ Should an earlier allocation already hold the same pointer, the debugger asserts and prints that earlier allocation's stack trace. The usual cause is a process clobbering the memory the allocator uses for its tracking structures. Since the allocator places its bookkeeping near the blocks it hands out, an overflow or underflow in a neighboring block can corrupt the memory HPHA relies on for tracking. When that happens, HPHA may treat an in-use block as "unused".
+ Writes a [quiet NaN] (qNaN) pattern (`0xFF, 0xC0, 0xC0, 0xFF`) across the memory. That helps surface particular uses of uninitialized memory and catches most — though not every — case. See [Deallocations](#memory-management-debugging-hpha-deallocations) for more on the qNaN pattern.

### Deallocations

On a memory deallocation, the debugger does the following:
+ Raises an assert when the debug record can't be located. Causes include double frees or freeing an invalid pointer.
+ Raises an assert when a guard is invalid. Every allocation tacks on an extra 16 bytes ("the guard") past its end. For instance, a 40-byte request gets 56 bytes assigned, with 16 reserved for the guard. Those 16 bytes are filled with random values that memory debugging also stores in the debug record. At deallocation time, the 16 bytes are compared against the copy in the debug record. A mismatch makes the debugger assert. That assert generally points to a memory overflow — writing past the requested size.

**Note**
This check can't catch a case where the overflow happens to write the very same random bytes, or one that writes past the 16-byte guard.
+ Raises an assert when the freed size differs from the allocated size. The requested size is recorded at allocation; if a different size is freed, something went wrong during deallocation.
+ Rewrites the freed memory with the qNaN pattern. That makes use-after-free easier to spot. Without it, the freed contents usually linger until some other code reuses the memory; filling the freed region with qNaN flushes out that anomalous access sooner.

### Reallocations

Depending on whether contiguous memory is on hand, a reallocation either grabs a new block or reuses the existing one.

#### Reallocation to a New Block

A new block is used when contiguous memory isn't available. In that case the debugger does the following:
+ Raises an assert when the prior allocation can't be found. Ordinarily the prior allocation is still around — the allocator makes a fresh allocation at a new address and copies the old contents into it. If the old pointer isn't in the debug records, the debugger asserts.
+ Raises an assert when the prior allocation's guard is invalid. For background on guards, see [Deallocations](#memory-management-debugging-hpha-deallocations).
+ Raises an assert when an earlier allocation shares the new allocation's address. See [Allocations](#memory-management-debugging-hpha-allocations) for details.
+ Writes the qNaN pattern into the new allocation. The old block gets copied over, so whatever is left unused in the new allocation should still carry the qNaN pattern.

#### Reallocation to an Existing Block

When contiguous memory is on hand, the existing block's pointer is reused. The debugger does the following:
+ Raises an assert when the allocation can't be found.
+ Raises an assert when the prior allocation's guard is invalid. For background on guards, see [Deallocations](#memory-management-debugging-hpha-deallocations).
+ Refreshes the debug record stack.
+ Writes a new guard, since the size has changed.

## Overrun Detection

### Overrun Detection

Available as an experimental feature from Lumberyard version 1.21 onward, overrun detection surfaces corrupted memory right when the corruption takes place. If you suspect that memory corruption traces back to reads or writes outside of allocated memory, this feature can help you pin it down.

**Note**
Overrun detection mode works much like the Microsoft Debugging Tools for Windows [GFlags with full page heap verification]. The difference is that it works with the Lumberyard memory allocators and needs no recompile.

### Prerequisites and Limitations

Lumberyard's overrun detection feature carries the following prerequisites and limitations:
+ Your project has to be built and run for Windows PC in either a Debug or a Profile build.
+ The feature is only offered on platforms backed by the Windows API.
+ Only allocations routed through the [Lumberyard allocators](memory-allocators.md) gain overrun detection. Anything that goes through `new` or `malloc` skips overrun detection unless you overload those functions to route through the Lumberyard allocators.

### When to Enable Overrun Detection

Overwritten memory most often announces itself as a crash with no clear cause. Such crashes tend to land in some low-level system or structure — an `AZStd::` container, say — or inside the memory allocator itself. A memory overrun is not the same thing as running out of memory.

### Enabling Overrun Detection

A setting in your project's `Game.xml` file switches overrun detection on.

**To enable overrun detection**

1. Open the `lumberyard_version\dev\project_name\Config\Game.xml` file belonging to your project.

1. Flip `useOverrunDetection` from its default of `false` over to `true`, as the following example shows.

```
   <Class name="bool" field="useOverrunDetection" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/>
   ```

### Using Overrun Detection

Once overrun detection is on, debug your game the way you normally would. Bear the following in mind:
+ With overrun detection enabled, your game runs noticeably slower and consumes far more memory.
+ When a system reads or writes past allocated memory, the game crashes and gives you a call stack at the offending read or write. That kind of invalid read or write carries the usual `Exception thrown: invalid read/write` message toward the end of the output. If you don't see that message, the exception isn't a memory read/write bug.
+ Should the game lock up rather than crash, pause the debugger to find where it stalled.

**Note**
The detector doesn't always hand memory back after acquiring it from the operating system. Its memory footprint can therefore climb as play goes on, depending on the game. Running out of memory while the detector is active produces a crash in either `WindowsPlatformAllocator::ReserveBytes` or `WindowsPlatformAllocator::CommitBytes`.

### Source Code Location

The source code lives at `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\OverrunDetectionAllocator.*`

## Modifying Project Settings for Mobile Device Games

### Modifying Project Settings for Mobile Device Games

The **Project Settings Tool** (PST) lets you make streamlined edits to project settings across every mobile platform at once. It surfaces properties drawn from all of the project settings files, so you can edit and save them together.

**Note**
You need Lumberyard Editor installed, plus an active project that has been created and set as the default, before the **Project Settings Tool** is usable.
For now, platform-specific configuration is limited to Android and iOS.

**Topics**
+ [Settings Files](#mobile-project-settings-tool-settings-files)
+ [Using the Project Settings Tool](#mobile-project-settings-tool-using)
+ [Properties](#mobile-project-settings-tool-properties)

### Settings Files

The settings files that the **Project Settings Tool** edits sit in each project's own directories. The primary one, [`project.json`](waf-files-projects-file.md), lives at the root of each project and holds cross-platform settings for platforms such as PC and Android. That same file also carries platform-specific settings for PC and Android.

The iOS project settings are found in `project_name\Root\Gem\Resources\PlatformLauncher\Info.plist`. Plist files use a particular flavor of XML that stores properties as dictionaries. Every plist file shares a handful of properties common across platforms, even though each file keeps its own copy.

To read more about `.plist` files, see [About Info.plist Keys and Values] and [Core Foundation Keys].

For iOS-specific settings, see [iOS Keys].

### Using the Project Settings Tool

The **Project Settings Tool** is where you adjust settings tied to the current project.

**To open the PST**

1. From Lumberyard Editor, choose **File**, **Project Settings**, **Project Settings Tool**.

1. Within the **Project Settings Tool**, look over and adjust your settings. Pausing on any property surfaces a tooltip with more detail; you can also consult [Properties](#mobile-project-settings-tool-properties).
   + The **Base Settings** apply to all platforms.
   + The **Platform Settings** section has tabs for platform-specific settings.

1. To roll the settings back to what's currently on disk (in your settings files) before saving, choose **Reload**.

![[The Project Settings Tool interface with Base Settings and Platform Settings.]]

### Image Previews

When a setting takes an image — **Icons** and **Splashscreens**, for instance — the **Project Settings Tool** renders a preview using the image destined for each dpi or size.

![[The Project Settings Tool displays image previews for image settings, such as for Splashscreens and Icons.]]

### Validation

As you type values into the **Project Settings Tool**, it checks them and flags any that don't fit the chosen setting.

An invalid value is marked by a red outline around the setting. Pausing on the setting also brings up the error message explaining why the field is invalid.

![[The Project Settings Tool displays a red outline and an error message for incompatible inputs on settings.]]

### Linked Properties

Properties that resemble one another can be linked together. Once linked, editing any one of them pushes the same change out to every other property in the link.

**To work with link properties**

1. In the **Project Settings Tool**, go to the property you'd like to link. Linkable properties carry a chain-link icon.

1. Hover over the link icon to see which properties are tied together. Linkable properties get linked automatically on load from the settings file whenever all the relevant properties already share a value.

1. Any link can be turned on or off. Clicking the icon enables a link, and every property it links to picks up the current value.

When a property's link is on and pointed at a valid property, the link icon shows intact with an orange outline.
![[The Bundle Identifier property is linked to the Android Package Name.]]

When a property's link is broken or off, the link icon shows broken and loses its orange outline.
![[The Package Name property is linked to the iOS Bundle Identifier.]]

1. Clicking the icon a second time disables the link.

**Note**
A few properties stay linked permanently and can't be disabled — for example **Base Settings - Project Name** and **iOS - Bundle Name**. This keeps properties that must match across platforms accurate. Should the **Project Settings Tool** find the always-linked properties disagreeing between settings files, the `project.json` values win.

### Reconfiguring the Project

Once you've made changes and saved them, the **Project Settings Tool** asks you to reconfigure your project.

![["For new settings to be applied the project must be reconfigured. Would you like to run configure now?"]]

Choosing to run the `configure` command sends its output to the bottom of the window. After the results read "Reconfiguration Finished," you can turn to the **Deployment Tool** to push the new changes to your device.

**Note**
Choose **Yes** if you want your changes deployed right away. Lumberyard Editor won't run `configure` on its own, nor will it prompt you to do so afterward.

![[The Project Settings Tool displays a successful configure and shows "Reconfiguration Finished."]]

### Properties

The properties below appear in the **Project Settings Tool**.

### Base Settings

The **Base Settings** properties hold for both Android and iOS.

****

| Property | Description |
| --- | --- |
| Project Name | Name that Lumberyard uses to identify the selected project. This value should not be changed. |
| Product Name | Name to be displayed in titles for the executables or apps. |
| Executable Name | File name of the application that runs the project. This value should not be changed. |
| Game Folder | Directory name that stores all of the project's code and resources. This value should not be changed. |
| Game Dll Name | File name of the DLL used to load the game. This value should not be changed. |
| Output Folder | Directory to which the packaged project is exported after being built. |
| Code Folder | A legacy setting that specifies the directory that contains code for the project. |

### Android Settings

The properties below live under **Platforms Settings** on the **Android** tab.

****

| Property | Description |
| --- | --- |
| Package Name | Android application package identifier. Used for generating the project-specific Java activity class and in the `AndroidManifest.xml`.  Must be in dot-separated format. |
| Version Name | Human-readable version number. Used to set the `android: versionName` tag in the `AndroidManifest.xml` and is displayed in [Google Play]. |
| Version Number | Internal application version number. Used to set the `android:versionCode` tag in the `AndroidManifest.xml`.  This value must always be greater than the previously submitted build. Otherwise, submission to Google Play will fail. |
| Orientation | Desired orientation of the Android application. Used to set the `android:screenOrientation` tag in the `AndroidManifest.xml`. |
| Public App Key | Application license key provided by Google Play. Required for using APK expansion files or other Google Play Services. |
| App Obfuscation Salt | Application-specific salt value for (un)obfuscation when using APK expansion files. |
| Rc Job PAK Override | Path to the RC job XML file used to override the normal PAK files generation used in release builds.  Path must be relative to `dev\Bin64\rc`. |
| Rc Job APK Override | Path to the RC job XML file used to override the normal APK Expansion file(s) generation used in release builds.  Path must be relative to `dev\Bin64\rc`. |
| Use Main APK | Specifies whether the Main APK Expansion file should be used. |
| Use Path PAK | Specifies whether the Patch APK Expansion file should be used. |
| Enable Screen Wake Lock | Enables the screen wake lock. If enabled, the device won't go to sleep while the app is running. |
| Disable Immersive Mode | Disables hiding of the top and bottom system bars. |
| Icons | All icon overrides for Android. The **Default** property is used on all overrides that are not explicitly specified. PNG images are required.  Resolutions must be 48px, 72px, 96px, 144px, and 192px. |
| Splashscreens | All splashscreen (the image shown while the app first loads) overrides for Android. The **Default** property is used on all overrides that are not explicitly specified. PNG images are required.  Resolution values are not strictly enforced but the recommended values are 1024 x 640, 1280 x 800, 1920 x 1200, and 2560 x 1600. |

### iOS Settings

The properties below live under **Platforms Settings** on the **iOS** tab.

****

| Property | Description |
| --- | --- |
| Bundle Name | Internal name of the bundle that iOS uses to identify it. This value should not be changed. |
| Display Name | User-visible name of the app that is shown in the app store. |
| Executable Name | Name of the bundle's generated XCode project. This value should not be changed. |
| Bundle Identifier | Uniquely identifies the bundle on iOS. This value should be in reverse-DNS format. |
| Version Name | Release version string for the app that is displayed in the [App Store]. |
| Version Number | Build version number string for the bundle.  This value must be greater than the previous submission to the App Store. |
| Development Region | Default language and region for the app. Defined by the region in which it was developed and the primary language used during development. |
| Requires Fullscreen | Specifies whether the app is required to run in full-screen mode. |
| Hide Status Bar | Specifies whether the status bar is initially hidden when the app launches. |
| Orientations | Select which orientations to enable on the iOS device: [[See the AWS documentation website for more details]] |
| Icons | All icon overrides for iOS. PNG images are required. All resolutions must be exactly as specified. |
| Launchscreens | All launch screen overrides for iOS. PNG images are required. All resolutions must be exactly as specified. |

### Override Images

For iOS devices, override images are kept under `project_root\Gem\Resources\platformLauncher\Images.xcassets`. Inside that directory, icons go in the `AppIcon.appiconset` directory and splashscreens go in the `LaunchImage.launchimage` directory.

**Example**
Below you can see the stock iOS icons and splashscreens. Selecting an override for any of these images replaces the one currently in use. That replacement takes effect when you choose **Save**, and it can't be undone.

![[Default iOS icons.]]

![[Default iOS splashscreens.]]
