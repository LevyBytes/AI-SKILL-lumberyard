# Waf Extensions: Waf Extensions, Compiling with IncrediBuild

<a id="source-waf-extensions"></a> <a id="source-waf-extensions-1"></a> <a id="source-compiling-with-incredibuild"></a>

For larger projects, Waf can hand compilation off to IncrediBuild 8.0.1 or newer, enabling distributed builds across a network.

The right package for your operating system has to be installed:
+  **Windows** or **Android** – IncrediBuild for Make and Build or Accelerated Dev Tools

To check which package your machine has set up, run this command from `C:\Program Files (x86)\Xoreax\IncrediBuild`: `xgConsole.exe /QUERYLICENSE`

That produces output such as:

```
> xgConsole.exe /QUERYLICENSE
  
License details:
----------------
Registered to: My Game Company
Up to XX Agents allowed
Maintenance expires on XX/XX/XXXX
  
Packages installed:
-------------------
  - IncrediBuild for Make && Build Tools
```

****

| To do this | Run this at a command line |
| --- | --- |
| Enable or disable IncrediBuild builds | use_incredibuild Tells Waf to distribute and parallelize the build through incredibuild where it can. The incredibuild package type has to be named according to the platform. |
| Adjust the maximum number of parallel tasks | incredibuild_max_cores |
| Determine which IncrediBuild package is configured for your machine | xgConsole.exe /QUERYLICENSE |

For IncrediBuild to run, Waf depends on certain packages plus the Windows registry key settings shown below. Editing the registry requires launching `lmbr_waf.bat` in **Administrator** mode.

Modify the settings in the Windows registry under the following key:

`HKEY_LOCAL_MACHINE\\Software\\Wow6432Node\\Xoreax\\Incredibuild\\Builder`

**Registry Settings**

| Name | Value | Description |
| --- | --- | --- |
| MaxConcurrentPDBs | 0 | Controls how many files can be processed in parallel. This optimization is also useful for MSBuild. |

**To enable IncrediBuild**

1. Open the `user_settings.options` file located in `/_WAF_`.

1. Inside the `user_settings.options` file, beneath **[Incredibuild Options]**, carry out the following:
   + Set the **use_incredibuild** flag to **True**.

1. Save your changes.

**Note**
A Visual Studio install, reinstall, or upgrade can wipe the Incredibuild Agent's settings or leave it needing an update. Once you have changed Visual Studio, verify that your Incredibuild Agent is still running.
