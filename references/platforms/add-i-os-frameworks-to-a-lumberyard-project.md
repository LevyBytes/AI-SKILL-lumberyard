# Add iOS Frameworks to a Lumberyard project

<a id="source-add-ios-frameworks-to-a-lumberyard-project-sharing-assets-between-windows-and-macos-creating-a-new-level-creating-levels-and-adding-environment-effects-"></a> <a id="source-overview"></a> <a id="source-add-ios-frameworks-to-a-lumberyard-project"></a> <a id="source-add-ios-frameworks-to-a-lumberyard-project-1"></a> <a id="source-include-frameworks-in-the-launchers-wscript"></a> <a id="source-add-library-search-paths"></a>

When you alter your core application on iOS, you might have to pull in bundled libraries for Darwin platforms known as [Frameworks]. A Framework is a versioned bundle of libraries plus their headers, packaged as one redistributable — the usual way to ship on Darwin-based platforms rather than as standalone `.dyld` libraries and header files. Building for iOS means these frameworks have to end up in your final application bundle and be code-signed alongside the rest of your binary. Since the headers ride along inside a Framework, you don't have to export them explicitly for the build system or your code to find them.

### Include frameworks in the launcher's `wscript`

This part of the guide takes you through setting up your project launcher's `wscript` to link and include Frameworks, as well as . Before going further, be sure you understand the general ideas behind Waf build scripts in Lumberyard. For more information, see [Waf Module Files (wscript)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-module-files-wscript.md).

1. Open the file `lumberyard_install_dir/dev/Code/LauncherUnified/wscript` in a text editor.

1.  Within the `package(pkg)` function, supply the **custom_frameworks** argument in your call to `pkg.package_game()`. That argument takes an array of paths to the frameworks you want included. Framework paths may be absolute or given relative to `lumberyard_install_dir/dev`.

```
   pkg.package_game(
           target            = '{}Launcher'.format(pkg.project),
           task_gen_name     = '{}ClientLauncher'.format(pkg.project),
           platforms         = ['appletv', 'darwin', 'ios'],
           client_only       = True,
           exclude_test      = True,
           custom_frameworks = [ path-to-framework-1, path-to-framework-2, ... ],
       )
```

1. Save and close the file.

1. Unless non-default framework locations also force you to adjust your `rpath` as the next section describes, build your project.

As the build runs, frameworks get copied into the `@executable_path/Frameworks` directory inside your application bundle.

### Add library search paths

When you've put Frameworks somewhere other than `@executable_path/Frameworks`, that directory has to be added to your project's `rpath`. iOS uses `rpath` data to locate dynamic libraries at runtime, so if your framework isn't a subdirectory of an `rpath` entry, your application can't load the framework library and may crash or hit other serious errors.

Follow these instructions to add an entry to your project's `rpath`.

1. Open the file `lumberyard_install_dir/dev/Code/LauncherUnified/wscript` in a text editor.

1.  Within the `build(bld)` function, add values to the `ios_rpath` argument in your call to `bld.CryLauncher()`. That argument takes an array of `rpath` values applied at runtime. Each `rpath` value should begin with `@executable_path`, which points at the root of the application bundle.

```
   bld.CryLauncher(
       # Common
       target              = 'ClientLauncher',
       file_list           = 'launcher.waf_files',
       pch                 = 'Launcher_precompiled.cpp',
       client_only         = True,
       exclude_test        = False,
       use                 = ['AzGameFramework'],
       includes            = [bld.Path('Code/CryEngine/CryCommon')],
       
       # Platform Specific
       platform_roots      = [{'root': 'Platform', 'export_includes': False}],
       ios_rpath           = ['@executable_path/Frameworks', my-framework-directory, ...],
       
       test_file_list      = ['launcher_test.waf_files'],
       test_use            = ['AzTest'],
       test_uselib         = ['GMOCK'],
       test_win_linkflags  = ['/SUBSYSTEM:CONSOLE']
   )
```
**Important**
Never strip out any values from this argument that you didn't put there yourself! Dropping any of the default `rpath` values will crash your application.

1. Save and close the file.

1. Rebuild your project.
