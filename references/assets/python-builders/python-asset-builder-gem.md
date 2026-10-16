# Python Asset Builder gem: Python Asset Builder gem, Enable the Python Asset Builder gem

<a id="source-python-asset-builder-gem"></a> <a id="source-python-asset-builder-gem-1"></a> <a id="source-enable-the-python-asset-builder-gem"></a>

**Python Asset Builder** lets you write Python scripts that handle custom assets coming out of content creation tools like Maya and Houdini, or any content tool whose file format you know.

For information on using **Python Asset Builder**, see [Process custom assets with Python Asset Builder](process-custom-assets-with-python-asset-builder.md).

### Enable the Python Asset Builder gem

Turning on the Python Asset Builder gem goes like this:

1. Through [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md), switch on the **Python Asset Builder** gem in your project.

1. Configure your project with the command below.

```
   lmbr_waf configure
```

1. Build your project with the command below.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
```

For more information on gems, see the [Gems system documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
