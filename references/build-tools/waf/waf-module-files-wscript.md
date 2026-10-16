# Waf Module Files \(wscript\): Waf Module Files \(wscript\), Waf Module Files (wscript), Lumberyard Engine Build Modules

<a id="source-waf-module-files-wscript"></a> <a id="source-waf-module-files-wscript-1"></a> <a id="source-lumberyard-engine-build-modules"></a>

Wscript files are Python source files carrying a fixed name and a set of rules tied to the project folder. In every folder, Waf finds and runs that folder's wscript file. A wscript can recurse into one or more subdirectories, lay out the build script for one or more modules, or do both at once.

As the primary project script files, wscript files can hold:
+ Behavior tailored to particular Waf commands
+ A range of module types and entries
+ The folder's build rules
+ Compile, link, and other settings defined per project or per target platform

At the root folder Lumberyard ships a wscript file whose jobs are:
+ Bringing in every supported module and tool that applies to a platform
+ Pulling in all the scripts needed to configure and build the engine
+ Establishing the options you can pass on the command line or via the default user options file at `_WAF_/user_settings.options`
+ Recursing down into the root-level `Code` and `Engine` folders

A compiled python script named `lmbr_waf.bat` sits at the root and drives the Waf commands through the root `wscript` file.

### Lumberyard Engine Build Modules

To help express the build rules for system modules, the Lumberyard Waf system supplies these predefined build modules:

****

| Build Module | Description | Consumers | Project Type |
| --- | --- | --- | --- |
| CryConsoleApplication | Build module for generic console applications | ShaderCacheGen | Executable |
| CryDedicatedServer | Build module for dedicated (server) game project launchers | FeaturesTestsDedicatedLauncher | Executable |
| CryEditor | Build module for Lumberyard Editor project | Editor | Executable |
| CryEngineModule | Build definition for CryEngine modules. Standard CryEngine modules autogenerate an RC file, if applicable. | Cry3DEngine, CryAction, CryAISystem, CryAnimation, CryEntitySystem, CryFont, CryInput, CryLiveCreate, CryMovie, CryNetwork, CryLobby, CryPhysics, CryScriptSystem, CrySoundSystem, CryAudioImplMiles, CryAudioImplNoSound, CryAudioImplSDLMixer, CryAudioImplWwise, CrySystem, CryRenderD3D11, CryRenderOpenGL, CryRenderNULL, CryD3DCompilerStub | Shared Library (non-release), Static Library (performance, release) |
| CryEngineNonRCModule | Version of the CryEngineModule that does not attempt to create an RC file | CrySoundUnitTests, LyShine, AssetTaggingTools | Shared Library |
| CryEngineStaticModule | Build module to create static libraries | lua, md5, LZSS, Lzma, expat, DBAPI, zlib, lz4, PRT | Static Library |
| CryFileContainer | Build module that acts as a placeholder for source files | CryCommon, CryAudioCommon, EditorAudioControlsBrowser | Non |
| CryLauncher | Build module for game project launchers | FeaturesTestsLauncher | Executable |
| CryPipelineModule | Build module for pipeline components | CryExport2014, CryExport2015, CryExport2016, MayaCryExport22014, MayaCryExport22015, MayaCryExport22016 | Custom |
| CryPlugin | Build module for Lumberyard Editor plugins | AssetTagging, CryDesigner, EditorDesc, EditorAnimation, EditorFbxImport, EditorGameDatabase, SchematycPlugin | Shared Library |
| CryPluginModule | Build module for Lumberyard Editor plugin modules | EditorCommon, PerforcePlugin | Shared Library |
| CryResourceCompiler | Build module for the resource compiler application | ResourceCompiler | Executable |
| CryResourceCompilerModule | Build module for resource compiler modules | CryPhysicsRC, CryXML, CryPerforce, ResourceCompilerABC, ResourceCompilerFBX, ResourceCompilerImage, ResourceCompilerPC, ResourceCompilerXML | Shared Library |
| CryStandAlonePlugin | Build module for Lumberyard Editor standalone plugins (does not link to any engine shared libraries) | EditorAudioControlsBrowser,EditorMiles, EditorNoSound,EditorWwise, FBXPlugin, FFMPEGPlugin, MetricsPlugin, PrototypeEditorPlugin, StateMachineEditorPlugin, UiEditor | Shared Library |
| CryUnitTestLauncher | Build module for unit test launchers | UnitTestLauncher | Executable |
