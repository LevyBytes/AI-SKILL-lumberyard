# Adding Qt 5 Content To Waf

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

### Adding Qt 5 Content to Waf

Qt 5 content can be folded into the Waf build system. You would normally author and edit the Qt source file in an IDE (integrated development environment) tool like Qt Designer. As with every file the Waf build system handles, the Qt source file has to be listed in the matching `*.waf_files` file for each project.

Intermediate files that call for extra compilation, such as the `.rcc` file emitted by the `.qrc` compiler, do not have to be named explicitly in those files or any other source file. On top of that, intermediate `.rcc` files never go into any uber files (when the uber file option is on), because they aren't compatible with uber files generally.

Turning Qt on for a given module means declaring it as a feature. Each module is configured by a `wscript` file in that module's directory. The `EditorUI_QT` module, for instance, keeps its `wscript` at `dev\Code\Sandbox\Plugins\EditorUI_QT\`. Enable Qt by editing that file and appending `['qt5']` to the `features` line, as the example below shows.

```
bld.CryEditorUiQt(
        # Settings
        target              = 'EditorUI_QT',
        vs_filter           = 'Sandbox/Plugins',
        file_list           = 'editorui_qt.waf_files',
        platforms           = ['win'],
        configurations      = ['debug', 'debug_test', 'profile', 'profile_test'],
        features            = ['qt5'],
```

### MOC (Meta-Object Compiler) Files

For header files that the Meta-Object Compiler (MOC) has to process during the build, the build system spots them by having their MOC output file pulled into the source `.cpp` file. So if `foo.h` is destined for MOC processing, the matching `foo.cpp` source has to carry the corresponding `#include` for the generated `.moc` file.

For example:

```
...
#include "foo.h"

..
..

#include <foo.moc>
```

Angled brackets are required on the `#include` for the `.moc` file because that generated `.moc` doesn't live in the local project directory but in an intermediate directory instead. The include path added to the project, moreover, derives from the mirrored project base inside the intermediate directory. Should the header file sit in a relative subdirectory, that subdirectory must also be part of the `#include` for the `.moc`, no matter where the `.cpp` file resides.

Say you move `foo.h` and `foo.cpp` down into the `\test` subdirectory; the outcome reads as follows:

```
...
#include "foo.h"   // This can still be relative to the current source file

...
..

#incude <test/foo.cpp>  // This needs to be relative to the base path for the project in the intermediate directory.
```

### QRC (QT Resource Collection) files

Qt resource collection (`.qrc`) files run through the Qt `.qrc` compiler. The resulting file keeps the same source name but takes an `.rcc` extension, and that `.rcc` file lands in the project's intermediate directory, mirroring whatever subdirectory it came from.

Say the file `foo.qrc` sits in the `\test` subdirectory; its generated `.rcc` then lands in the `\test` subdirectory beneath the project's intermediate directory structure. There's no need to name the generated `.rcc` file in any source file yourself, as it gets registered as a build task for the project.

Below is an example of what an `ObjectPanel.qrc` file holds:

```
<RCC>
    <qresource prefix="/Panels/ObjectPanel">
        <file alias="icon_layers.png">res/icon_layers.png</file>
    </qresource>
</RCC>
```

For more information, see [The Qt Resource System] documentation.

### UI Files

Designer UI files are handled by the Qt UIC (user interface compiler). Its output file gets an `.h` header extension, and `ui_` is prepended to the source name. The resulting header file is built in the project's intermediate directory, mirroring its place in the project.

Say the file `foo.ui` sits in a `\test` subfolder; the generated `ui_test.h` then ends up in that `\test` subfolder beneath the project's intermediate folder structure.

The rule for including the generated header file is the same one used for the moc include, as follows:

```
...
#include "foo.h"
...
#include <test/ui_foo.h>  // Path is relative to the project root
```

### Qt Linguist (TS) files

Qt Linguist files (`.ts`) are run through Qt and come out as `.qm` files. Those `.qm` files are folded automatically into a single `.qrc` file named by the `langname` attribute in the wscript file, and that `.qrc` file is added as a build task just like the project's other `.qrc` files.

The example below shows the required `langname` attribute being added to a wscript file:

```
...
def build(bld):
    bld.CryPlugin(
       ...
        langname = 'en-us',
        ...
```

Loading of the `.qm` files happens through the QTranslator module, and the Qt resource directory matches the source directory relatively. So if a `foo_en-us.ts` file sits in a `\test` subdirectory, that is the very directory you reference when loading the resource, as the example below shows:

```
...
#include <QTranslator>
...

...
void main() {

...
    QTranslator* translator = new QTranslator();
    translator->load("foo_en-us.qm",":/test");
...

}
```
