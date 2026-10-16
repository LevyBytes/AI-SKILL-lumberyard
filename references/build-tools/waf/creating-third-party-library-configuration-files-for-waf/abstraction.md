# Creating Third\-Party Library Configuration Files for Waf: Abstraction

<a id="source-abstraction"></a>

Between the third-party library's details and the project or module that consumes it, the third-party identifiers add an abstraction layer. Because of that layer, no consuming project or module needs you to wire in its library paths and include headers by hand. The `uselib` mechanism, together with the third-party identifier, instead delivers whatever paths, libraries, and custom rules are called for.

Say, for instance, you have two third-party libraries, `StaticLibA` and `DynamicLibB`, and you want to link them into the test project `ProjectOne`. Without the `uselib` system, `ProjectOne`'s `wscript` file would read like the following:

**Example**
**`ProjectOne\wscript`**

```
def build(bld):
    bld.LumberyardSharedLibrary(
        target = 'ProjectOne',
        ...
        includes = ['3rdParty/StaticLibA/includes',
                    '3rdParty/DynamicLibB/includes'],
        win_stlibpath = ['3rdParty/StaticLibA/win32/lib'],
        darwin_stlibpath = ['3rdParty/StaticLibA/osx/lib'],
        ...
        win_libpath = ['3rdParty/DynamicLibB/win32/bin'],
        darwin_libpath = ['3rdParty/DynamicLibB/osx/bin'],
        ...
        lib = ['staticliba', 'dynamiclibb'],
        ...
        win_copy_dependent_files = ['3rdParty/DynamicLibB/win32/bin/dynamiclibb.dll'],
        darwin_copy_dependent_files = ['3rdParty/DynamicLibB/win32/bin/libdynamiclibb.dylib'],
        ...
    )
```

In its place, you could supply the following third-party configuration files for the two libraries, as the examples below show:

**Example**
**`StaticLibA.json`**

```
{
    "name": "STATIC_LIB_A",
    "source": "3rdParty",
    "description": "My Static Library A",
    "includes": "includes",
    "platform": {
        "win_x64_vs2017": {
            "libpath": [
                "win32/lib"
            ],
            "lib": ["staticliba.lib"]
        },
        "darwin_x64": {
            "libpath": [
                "osx/lib"
            ],
            "lib": ["libstaticlibb.a"]
        }
    }
}
```

**Example**
**`DynamicLibB.json`**


Prerequisites: [owning command, object or section context](key-features.md).
