# Adding Qt 5 Content To Waf: UI Files, Qt Linguist (TS) files

<a id="source-ui-files"></a> <a id="source-qt-linguist-ts-files"></a>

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

Prerequisites: [owning command, object or section context](moc-meta-object-compiler-files.md).
