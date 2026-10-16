# Using the `sys_asserts` Console Variable \(CVAR\)

<a id="source-using-the-sys_asserts-console-variable-cvar"></a> <a id="source-using-the-sys_asserts-console-variable-cvar-1"></a> <a id="source-example-outputs"></a> <a id="source-setting-the-assert-level-at-initialization"></a> <a id="source-setting-the-assert-level-at-runtime"></a> <a id="source-setting-the-assert-level-for-mobile-devices"></a> <a id="source-setting-an-assert-in-source-code"></a>

Use the `sys_asserts` console variable to control assert notifications in Lumberyard. The table below lists the values you can set and what each one does.

| Value | Description |
| --- | --- |
| 0 | Ignore assert condition checks. Assert expressions are not evaluated. This option offers the best performance of all of these values. |
| 1 | If asserts and assert call stacks are available, they are logged and printed to the console or terminal. This is the default value. |
| 2 | If asserts and assert call stacks are available, they are logged and printed to the console or terminal. This value displays a dialog box with options to ignore the current assert, ignore all asserts, or break on the assert. |

**Note**
Before Lumberyard version 1.21, attaching a debugger and tripping an assert caused the debugger to halt on a breakpoint at that assert. Under the current behavior, asserts are written to the log when `sys_asserts=1` and shown in a dialog box when `sys_asserts=2`. That gives you the choice of breaking on an assert instead of having it happen on its own.

### Example Outputs

Setting `sys_asserts=1` yields output along these lines:

```
(System) - Trace::Assert
e:\dev\Code\CryEngine\Cry3DEngine\Particle.cpp(1289): (68792) 'void __cdecl CParticle::Update(const struct SParticleUpdateContext &,float,bool)'
(System) - e:\dev\code\cryengine\cry3dengine\particle.cpp (1290) : CParticle::Update
(System) - e:\dev\code\cryengine\cry3dengine\particlecontainer.cpp (777) : CParticleContainer::UpdateParticleStates
(System) - e:\dev\code\cryengine\cry3dengine\particlecontainer.cpp (731) : CParticleContainer::UpdateParticles
(System) - e:\dev\code\cryengine\cry3dengine\particleemitter.cpp (87) : <lambda_11fc931574fd38d67807576e751a0e04>::operator()
```

Setting `sys_asserts=2` brings up a dialog box resembling this:

Illustration: Assert dialog box ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-using-asserts.md)).

The choices in the **Assert** dialog box are described in the table below.

****

| Option | Description |
| --- | --- |
| Ignore | Ignores the current assert and continues running the application. The same assert no longer triggers the dialog box to display. |
| Ignore All | Prevents the current assert and all future asserts from displaying a dialog box. To prevent decreases in performance, prints debug information to the log only after completion. |
| Break | Breaks on the assert. If a debugger is attached, creates a breakpoint and breaks at the breakpoint in the debugger. If a debugger is not attached, stops the application. |

### Setting the Assert Level at Initialization

To fix the assert level when the engine initializes, add a line to a project's `game.cfg` file. The example below is a `game.cfg` file for the SamplesProject.

```
sys_game_name = "SamplesProject"
sys_localization_folder = Localization
ca_useIMG_CAF = 0
collision_classes = "Ship=0,Shield=1,Asteroid=2"
r_DisplayInfo=3
sys_asserts=2
```

### Setting the Assert Level at Runtime

The `sys_asserts` console variable can also be set on the fly from the console window. An example appears in the image below.

Illustration: Setting the sys_asserts console variable at runtime. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-using-asserts.md)).

### Setting the Assert Level for Mobile Devices

For debugging on mobile platforms, the Windows-based [Universal Remote Console](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-remote-console.md) lets you set the assert level from the application's command-line window.

Illustration: Using the Universal Remote Console to set the assert level for mobile platforms. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-using-asserts.md)).

### **Setting an Assert in Source Code**

To place an assert in source code, call the `AZ_Assert` macro.

```
AZ_Assert(m_useCount >= 0, "AssetData has been deleted")
```

For details, see [Tracing](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cpp-best-practices-lumberyard-tracing.md).
