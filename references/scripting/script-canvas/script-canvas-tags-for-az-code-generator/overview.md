# Script Canvas Tags for AZ Code Generator: Script Canvas Tags for AZ Code Generator

<a id="source-script-canvas-tags-for-az-code-generator"></a> <a id="source-script-canvas-tags-for-az-code-generator-1"></a>

Script Canvas ships an assortment of tags for AZ Code Generator to consume, all located in the source at `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\CodeGen\CodeGen.h`. Since the code itself documents each tag thoroughly, this guide concentrates on how you put them to use rather than describing every tag exhaustively.

To illustrate, the **Delay** node below exercises several different code generation features. Its source files sit in `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time`.

First up is `ScriptCanvas_Node`, found in `Countdown.h`. Placed on a node's class declaration, this tag emits the reflection the node requires.

```
ScriptCanvas_Node(Countdown,
    ScriptCanvas_Node::Name("Delay")
    ScriptCanvas_Node::Uuid("{FAEADF5A-F7D9-415A-A3E8-F534BD379B9A}")
    ScriptCanvas_Node::Description("Counts down time from a specified value.")
);
```

Although the class is named `Countdown` under the hood, the code declares **Delay** as the name shown in the Script Canvas editor. From the `ScriptCanvas_Node` tag, AZ Code Generator emits the following into `Countdown.generated.h`:

```
#define AZ_GENERATED_Countdown \
public: \
    AZ_COMPONENT(Countdown, "{FAEADF5A-F7D9-415A-A3E8-F534BD379B9A}", ScriptCanvas::Node ); \
    static void Reflect(AZ::ReflectContext* reflection); \
    void ConfigureSlots() override; \
    bool IsEntryPoint() const override; \
    using Node::GetInput; \
    friend struct CountdownProperty;
```

When you compile the project, `ScriptCanvas_Node` resolves like this in the `CodeGen.h` file:

```
define ScriptCanvas_Node(ClassName, ...) AZ_JOIN(AZ_GENERATED_, ClassName)
```

At compile time, the preprocessor locates `AZ_GENERATED_Countdown` inside `Countdown.generated.h` and swaps that macro out for the generated code.
