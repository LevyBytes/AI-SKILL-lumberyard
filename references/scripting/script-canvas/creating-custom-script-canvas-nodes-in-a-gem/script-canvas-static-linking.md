# Creating Custom Script Canvas Nodes in a Gem



```
      use             = [ 'AzFramework', 'ScriptCanvas' ],  # Ensures that the core ScriptCanvas code is statically linked.
      features        = ['az_code_gen'], # Enables AZ Code Generator for this gem.
      az_code_gen     = AZ_CODEGEN_ARGS, # Applies the configuration parameters that you previously defined.
```


1. The final block supplies the Editor Gem's configuration.

```
      editor = dict(
          az_code_gen = AZ_CODEGEN_ARGS,
          file_list = [ 'startingpointinput_editor.waf_files' ],
      )
```


Because Script Canvas serves both as an edit-time tool and as a runtime system, your gem has to ship an Editor Gem. That way the right `.dll` files, carrying the relevant symbols, load both during compilation and at run time.


Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
