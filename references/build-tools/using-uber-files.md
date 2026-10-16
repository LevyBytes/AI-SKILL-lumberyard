# Using Uber Files: Using Uber Files, Configuring Waf

<a id="source-using-uber-files"></a> <a id="source-using-uber-files-1"></a> <a id="source-configuring-waf"></a>

By rolling several C and CPP files into one compilation unit, uber files cut down the input/output toll on compile time and help bring build times down.

Code that goes into uber files has to honor these coding standards:
+ No global statics in the global namespace
+ No global 'using namespace' declarations

Waf compile jobs draw files from the *.waf_files lists. Those files follow this format:

```
{
  "<uber_file>": {
    "<source_filter_name>": [
      "file1.h",
      "file1.cpp"
    ]
  }
}
```

Valid values for `<uber_file>` are:
+ **none** – Files listed here are barred from uber files. If your module is to use precompiled headers, list them here.
+ **auto** – Files listed here get merged by Waf into modules tuned for compile time. Files merged this way are ordered by absolute path first, then joined until the file-size path is hit. For the same set of input files and the same size limit, the resulting combination has to come out deterministic.

File size limits change with the kind of compilation:
  + 200K – Suggested for compiling remotely using Incredibuild
  + 300K – Default setting and suggested for compiling locally using an SSD
  + 400-500K – Suggested for compiling using an HDD

Set the file size either by updating the **uber_file_size** value in the `user_settings` file or by running this command: `--uber-file-size`
+ **somefilename.cpp** – Files listed here are merged into `somefilename.cpp`. That is handy when only certain files can be combined together or when you want to group platform-specific code.

Most waf_files lists ought to carry one `none` section holding the precompiled header and one `auto` section holding everything else.

### Configuring Waf

For compile times that are as good as possible, apply the following:
+ **use_uber_files** = `True`
+ **max_parallel_link** = `4`
+ **use_incredibuild** = `True`
+ **incredibuild_max_cores** = `128`
