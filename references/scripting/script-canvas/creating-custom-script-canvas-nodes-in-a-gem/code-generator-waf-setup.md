# Creating Custom Script Canvas Nodes in a Gem



```
   def build(bld): 
   ########################################################################################
   # Need to build a /dev relative path; otherwise, a gem/code relative path is used.
   ########################################################################################
       import os
       driver_node = bld.path.find_or_declare('Gems/ScriptCanvas/Code/Include/ScriptCanvas/')
       gem_node = bld.path.find_or_declare('Gems/StartingPointInput/Code/')
       script_canvas_dir = driver_node.path_from(gem_node)
   ######################################################################################## 
       AZ_CODEGEN_ARGS = az_code_gen = [{
                   'files'   : ['Source/InputNode.h',],
                   'scripts' : [os.path.join(script_canvas_dir, 'CodeGen/Drivers/ScriptCanvasNode.py')],
                   'arguments' : [
                                   #'-OnlyRunDiagnosticsOnMainFile=true',
                                   #'-SuppressDiagnostics=false',
                                   #'-SuppressErrorsAsWarnings=false',
                                   #'-output-redirection=file',
                                   '-SuppressIncludeNotFoundError=false',
                               ],
                   'options' : ['PrintOutputRedirectionFile']
               }] 
       bld.DefineGem(
           use    = [ 'AzFramework', 'ScriptCanvas' ],
           includes = [ bld.Path('Code/CryEngine/CryAction'),
                        bld.Path('Code/CryEngine')
                         ],
           export_includes = [bld.Path('Code/CryEngine')], 
           # Suppressing level 1 warning C4351 on windows
           # new behavior: elements of array 'array' will be default initialized
           # https://msdn.microsoft.com/en-us/library/1ywe7hcy.aspx
           win_cxxflags = ['/wd4351'],
           features        = ['az_code_gen'],
           win_defines = [], 
           file_list = [ 'startingpointinput.waf_files' ],
           test_all_file_list  = ['startingpointinput_tests.waf_files'], 
           az_code_gen = AZ_CODEGEN_ARGS, 
           ########################################
           # Editor Gem configuration
           editor = dict( 
               az_code_gen = AZ_CODEGEN_ARGS,
               file_list = [ 'startingpointinput_editor.waf_files' ],
           )
           ########################################
       )
```

1. The first block of the `.wscript` file points AZ Code Generator at the Script Canvas drivers and templates. This block can't be skipped.

```
import os

def configure_node_paths(bld):
    driver_node = bld.path.find_or_declare('Gems/ScriptCanvas/Code/Include/ScriptCanvas/')
    gem_node = bld.path.find_or_declare('Gems/StartingPointInput/Code/')
    script_canvas_dir = driver_node.path_from(gem_node)
    return script_canvas_dir
```


1. In the following block, build a configuration object naming the files AZ Code Generator should process. For the sake of build speed, AZ Code Generator only touches files you call out in the wscript file. That means the `files` section must list the source file of every new node you want AZ Code Generator to run on:

```
      AZ_CODEGEN_ARGS = az_code_gen = [{
                      'files'   : ['Source/InputNode.h',],
                      'scripts' : [os.path.join(script_canvas_dir, 'CodeGen/Drivers/ScriptCanvasNode.py')],
                  }]
      # Note: Only the files specified in the above 'files' section will be run through AZ Code Generator !
```


1. Wire the gem up to use AZ Code Generator.


Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
