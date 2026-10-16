# Using the Waf Build System: Using the Waf Build System

<a id="source-using-the-waf-build-system"></a> <a id="source-using-the-waf-build-system-1"></a>

Lumberyard adopts the Waf build system so you can move between different build pipelines and so that only what's required gets built. Extensions such as automatic project generation, or a simple GUI, let you tailor the command-line base system to your project's needs.

Waf can be run through the following methods:
+ Command line window
+ Waf-generated, Visual Studio solution file. Alongside the projects named in the chosen project specs, Waf produces a Visual Studio solution file. When the same project appears in more than one spec file, only a single project file gets created to avoid duplicates. Waf reads the project specs to figure out the projects, project filters, and possible build configurations, and it reads the wscript files to identify each project definition.

**Note**
Waf works with the version of Python 3 that ships bundled with Lumberyard.

Bundled with Lumberyard is the [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md), a standalone application through which you tell Waf which game templates and assets (Gems) belong in the game build.

**Topics**
+ [Waf File System](waf-file-system.md)
+ [Waf Commands and Options](waf-commands-and-options/waf-configuration.md)
+ [Waf Supported Operating Systems and Compilers](waf-supported-operating-systems-and-compilers.md)
+ [Waf Project Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-project-settings.md)
+ [Using the Waf Artifacts Cache](using-the-waf-artifacts-cache/improvements-in-build-time.md)
+ [Adding Third-Party Libraries](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-adding-third-party-libraries.md)
+ [Creating Third-Party Library Configuration Files for Waf](creating-third-party-library-configuration-files-for-waf/key-features.md)
+ [Waf Extensions](waf-extensions/compiling-with-incredi-build.md)
+ [Using Waf](using-waf.md)
+ [Adding User Settings to Waf](adding-user-settings-to-waf/overview.md)
+ [Adding Qt 5 Content to Waf](adding-qt-5-content-to-waf/moc-meta-object-compiler-files.md)
+ [Using Uber Files](../using-uber-files.md)
+ [Debugging Waf](debugging-waf.md)
