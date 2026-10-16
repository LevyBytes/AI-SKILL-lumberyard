# Waf File Lists \(\*\.waf\_files\)

<a id="source-waf-file-lists-waf_files"></a> <a id="source-waf-file-lists-waf_files-1"></a> <a id="source-file-structure"></a> <a id="source-using-uber-mode"></a> <a id="source-limiting-the-uber-file-byte-size"></a>

Standard Waf names the source files to compile straight up, as a list passed to the `Source` keyword. That plain file list, however, leaves out support for these Lumberyard features:
+ **Uber Files**

By bundling several files into one compilable unit, uber files speed up builds and shrink the resulting binaries. Combining every file cleanly isn't always achievable without editing source code, though, so the `.waf_files` file list gives you a way to group files yourself and steer clear of collisions.
+ **Visual Studio Filters**

The `.waf_files` mechanism additionally lets you spell out which source files belong to a given Microsoft Visual Studio filter. Because Visual Studio's solution explorer doesn't always mirror the on-disk files and folder layout accurately, it relies on filters. In Lumberyard there are situations where several projects draw on a shared pool of source code that sits outside any one project directory. Being able to set filters manually is what lets Lumberyard keep that sharing intact.

Source-file paths written inside a `.waf_files` file are taken relative to the `.waf_files` file's own location. You may also point [aliases](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-third-party-library-configurations.md#waf-third-party-library-configurations-using-aliases) at third-party directories for the case where a third-party library ships as source code.

### File Structure

There are three levels to how a `.waf_files` file is organized:
+ **Level 1 – Uber file grouping**

With uber files turned on for a build, Waf reads this dictionary of uber-file-name keys to build the uber files, each one merging the files named in its group. Since uber files apply only to C++ source, every uber file name must carry a C++ source extension (`.cpp` or `.cc`, say) and must be unique across the list.

Level 1 key names can also include the following special key words:
  + **none** – Files placed under `none` stay out of every uber file, even when uber mode is on.
  + **auto** – Files here are merged into uber files automatically, bounded by a configured uber-file size limit.
+ **Level 2 – Visual Studio filter specification**

This dictionary's key names map to the directory filters that Waf generates in the Visual Studio projects. A key supports a path-style value using '/' delimiters, letting you lay out directory structures for the filter. When the source files should land at the project's root level in Visual Studio, the reserved key name `Root` applies.
+ **Level 3 – List of source files**

Under each Visual Studio filter key name goes the list of source files, given relative to where the `.waf_files` file lives. Waf file lists support file globbing as well. See the File Globbing section in this topic for details.

### Using Uber Mode

You turn uber mode on through the `use_uber_files` attribute in the `user_settings.options` file, like so:

```
use_uber_files = False
```

Once uber mode is on, Waf takes the Level 1 grouping data and assembles uber files to combine for compilation.

Keep these pointers in mind when deciding how to apply uber mode:
+ To skip uber-file creation and compile each file on its own, give the file group the value `none`.
+ To let Waf sort files into uber files for you, use `auto`.
+ To name a specific uber source file that gathers the source files, supply that uber source file's name.

The structure looks like this.

```
{
    "none": {
        "Source Files": [
           ...
        ],
     ..
     },
     "auto": {
        "Source Files": [
           ...
        ],
     ..
     },
     "my_uber_file.cpp": [
        "Source Files": [
           ...
        ],
     ..
     }
}
```

### Limiting the Uber File Byte Size

With `auto` in effect, Waf caps each uber file at the byte limit set by the `uber_file_size` attribute in the `user_settings.options` file, as below:

```
uber_file_size = 307200
```
