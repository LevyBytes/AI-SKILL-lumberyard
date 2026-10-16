# Waf Commands and Options: Build Configuration, Multiplayer Configuration

<a id="source-build-configuration"></a> <a id="source-multiplayer-configuration"></a>

Once Waf has been configured, the build command becomes available.

The syntax follows this pattern:

```
lmbr_waf build_platform_configuration -p spec
```

These are the commands and options you can use:
+ configure – Required ahead of every clean or build command. It loads all modules, configs, and project specs, then validates and prepares the cached working build Python file.
+ build_* – Compiles the named project spec for the named platform and configuration.
+ package_* – Produces a runnable package of the named project spec for the named platform and configuration on platforms that support it. Supported operating systems and devices include Android, iOS, and macOS.
+ deploy_* – Sends the named project spec for the named platform and configuration out to a remote device on supported platforms. Supported operating systems and devices include Android.
+ clean_* – Removes the intermediate and target files that were produced for a given platform and configuration.

Here is how you build release for Windows x64 against Visual Studio 2017:

```
lmbr_waf build_win_x64_vs2017_release -p all
```

**Note**
Running clean_* and build_* together amounts to a rebuild.

**Configure command options**

Command options can be supplied at build time, and when supplied they take precedence over whatever is set in the `user_settings.options` file. For more information, see [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-user-options-and-settings.md#waf-files-user-settings).

From a project spec, only the modules that work with each project configuration get built. When a spec defines a module that can be built only in debug or profile, that project is left out of compilation under performance mode.

**Project configurations parameters**

| Configuration | Asserts | Profiling | Optimization | Logging | Description |
| --- | --- | --- | --- | --- | --- |
| debug | Yes | All | Minimum | Yes | Slowest – Geared toward debugging, with asserts on, every profiling feature on, and logging on. |
| profile | No | All | Medium | Yes | Fast – Balances debugging against performance, keeping every profiling feature and logging turned on. |
| performance | No | Few | Maximum | No | Very fast – Runs close to release speed but leaves a few profiling features on; hard to debug; logging off. |
| release | No | None | Maximum | No | Fastest – Top performance; hardest to debug; no profiling features; logging off. |

**Build command project spec options**

| Spec | Platform | Configuration | Description |
| --- | --- | --- | --- |
| all | win_x64_vs2017, win_x64_vs2019, darwin_x64 | Debug, profile, performance, release | Spec that builds the engine, editor, plugins, and tools |
| game_and_engine | win_x64_vs2017, win_x64_vs2019, darwin_x64, linux_x64 | Debug, profile, performance, release | Spec that builds the engine together with the game project |
| dcc_plugins | win_x64_vs2017, win_x64_vs2019 | Debug, profile | Spec that builds the asset-pipeline tools |
| resource_compiler | win_x64_vs2017, win_x64_vs2019 | Debug, profile | Spec that builds nothing but the Resource Compiler |

**Build configuration options**

| Option | Description |
| --- | --- |
| --progress | Displays build progress, refreshing in real time. |
| --project-spec | Names the project spec to apply when cleaning or building the project. |
| --show-includes | Displays the includes for every compiled file. |
| --target | Names the target to build along with its dependencies. That target has to exist in the named project spec; if it doesn't, every target in the project spec gets built. |

**Command Chaining Options**

| Command | Option | Description |
| --- | --- | --- |
| build_* | ‑‑package‑projects‑automatically=(True | False) Automatically runs the package command after each successful build command, where available. The default is `True`. Supported platforms include Android, iOS, and macOS. The following example runs only the build command: lmbr_waf -p all build_android_armv8_clang_profile --package-projects-automatically=True |
| build_* package_* | --deploy-platform_root=(True | False) Automatically sends a deploy command to remove devices after each successful package generated, where available. Can be combined with --package-projects-automatically=True in a build command to chain all three commands. The default is `True`.Supported platforms include Android.*platform_root* example:android_armv8_clang => android (--deploy-android)The following example runs only the package command: lmbr_waf package_android_armv8_clang_profile --deploy-android=False The following command ensures that all three commands (build, package, and deploy) run:lmbr_waf -p all build_android_armv8_clang_profile --package-projects-automatically=True --deploy-android=True |

### Multiplayer Configuration

Building the dedicated server is a prerequisite for compiling any multiplayer information. That step yields a `Bin64.Dedicated` directory holding the dedicated server's binaries directory and its configuration files.

Compile the dedicated server by issuing the build command that matches your Visual Studio version:

```
lmbr_waf build_win_x64_vs2017_profile_dedicated -p dedicated_server
```


Prerequisites: [owning command, object or section context](waf-configuration.md).
