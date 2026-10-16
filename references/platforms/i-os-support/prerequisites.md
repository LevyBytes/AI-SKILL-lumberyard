# iOS Support

<a id="source-ios-support-quick-start-running-the-samples-project-on-ios-devices-using-virtual-file-system-with-ios-legal-"></a> <a id="source-overview"></a> <a id="source-ios-support"></a> <a id="source-ios-support-1"></a> <a id="source-prerequisites"></a> <a id="source-lumberyard-binaries"></a> <a id="source-anatomy-of-a-lumberyard-ios-app"></a> <a id="source-development-app"></a> <a id="source-vfs-app"></a>

Lumberyard lets you build applications for [iOS devices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-support-intro.md). This section's topics walk you through generating assets your app can load and through building and debugging code. You'll also see the different app types you can produce for development or for public release.

Lumberyard bundles four iOS-supported sample projects you can study to learn how to build assets for iOS games with Asset Processor, compile shaders with the remote shader compiler, and build and deploy iOS apps using the Lumberyard build tools. For more information, see [Using Lumberyard sample projects and levels](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-projects-levels-intro.md).

Lumberyard has the following minimum requirements for iOS:

****

| --- |--- |
| CPU | ARM v8 or newer |
| GPU | A8 or newerSupports Metal |
| OS | iOS 13 or newer |
| Example devices | iPhone 6 and newer |

### Prerequisites

To build apps for iOS devices, you must have the following:
+ [Xcode 11] or later
+ iOS 13 SDK or later
+ [Lumberyard Mac Support Files]
+ Lumberyard installed on a Windows computer
+ Lumberyard installed on a macOS computer
+ Familiarity with Lumberyard Editor, the Shader Compiler, and Asset Processor
+ Ability to build from a command line tool
+ Previously built the macOS code and optionally the PC code

To prepare your environment, run the Lumberyard Setup Assistant (found in the `lumberyard_version\dev\Tools\LmbrSetup\Mac` directory) and select the following:
+ **Compile the game code**
+ **Compile the engine and asset pipeline**
+ **Compile the Lumberyard Editor and tools**
+ **Compile for iOS devices**

The Setup Assistant then installs the third-party software and SDKs you'll need.

### Lumberyard Binaries

As it installs, Lumberyard sets up these directories for its binaries:

**Mac**
+ `BinMac64`

**PC**
+ `Bin64vc141` (for binaries generated with Visual Studio 2017)

### Anatomy of a Lumberyard iOS App

The Lumberyard build system can turn out these kinds of applications:
+ Development app
+ VFS app
+ Release app

**Note**
At present, Lumberyard Editor runs on Windows only. Export each level of your game project before running Asset Processor on your assets.

### Development App

A Development app is what you'll lean on through most of your development cycle. For shaders to be compiled into a format the iOS device understands, the app has to connect to the Remote Shader Compiler. That connection runs over WiFi or through Asset Processor. Asset Processor produces the Development app executable along with its assets, which may be loose files or PAK files.

Illustration: The Development app contains the Lumberyard executable and assets. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-intro.md)).

Illustration: The Development app connects to the remote shader compiler. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-intro.md)).

### VFS App

The VFS app pairs with the Virtual Filing System (VFS). It resembles a Development app but additionally carries the `bootstrap.cfg` and `game.xml` configuration files in your build. Once it reads those files, the app reaches out to your macOS or Windows machine and pulls its assets from the local `Cache` directory. That lets you iterate on content and watch the changes appear on your device in real time.

Here too the app has to connect to the Remote Shader Compiler so shaders compile into a format the iOS device reads. The connection runs over WiFi or through Asset Processor at startup. Optionally, you can route Remote Compiler traffic through Asset Processor.

Illustration: The Virtual Filing System (VFS) app contains the Lumberyard executable, bootstrap.cfg file, and the game.xml file. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-intro.md)).

Illustration: The VFS app connects to the Asset Processor on startup. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-intro.md)).
