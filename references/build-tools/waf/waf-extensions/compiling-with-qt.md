# Waf Extensions: Compiling with QT

<a id="source-compiling-with-qt"></a>

Compilation of QT5 `.moc` Meta-Object-Compiler files is supported by Waf. Switch compilation of specific files on or off by attaching the `qt5` feature to your Waf Module (wscript) file and then listing the files you want compiled.

A Waf Module (wscript) file might look like the following:

```
# wscript relative path
QT_TO_MOC_FILES = [
    'MyQTFile.h',
    'MyOtherQTFile.h',
    ...
    ]
 
def build(bld):   
    bld.CryPlugin(
        target      = 'MyQTPlugin',
        vs_filter   = 'Plugins',
        file_list   = 'file_list.waf_files', 
       
        features        = ['qt5'], # add the QT5 moc feature to this Waf module
       
    )
```


Prerequisites: [owning command, object or section context](compiling-with-incredi-build.md).
