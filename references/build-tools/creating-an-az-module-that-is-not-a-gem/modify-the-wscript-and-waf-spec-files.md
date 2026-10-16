# Creating an AZ Module That Is Not a Gem: D. Modify the Wscript and Waf Spec Files

<a id="source-d-modify-the-wscript-and-waf-spec-files"></a>

Your next job is to edit the default wscript file to drop the gem-specific commands, register your module's directory in the wscript, and list your module in the right [waf spec files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-spec-file.md).

**To modify the wscript and waf spec files**

1.  Reshape the wscript's contents so they look like this:

```
   def build(bld):
       bld.CryEngineModule(
           target          = 'HelloWorld',
           vs_filter       = 'Game', # visual studio filter path
           file_list       = 'HelloWorld.waf_files',
           platforms       = ['all'],
           configurations  = ['all'],
           pch             = ['source/StdAfx.h'], 
           use             = ['AzFramework'],
           includes        = ['include', 'source'],
       )
```

1. Modify the wscript in a parent directory so that waf recurses your module's directory, as in the following example.

```
   # ...
    
   SUBFOLDERS = [
       # ...,
       'HelloWorld'
       ]
    
   # ...
```

1. To enable waf to build your module, add the module to the appropriate waf spec files in your Lumberyard directory (`dev\_WAF_\specs\*.json`), as in the following example:

```
   {
       // ...
       "modules":
       [
           // ...
           "HelloWorld"
       ]
       // ...
   }
```


Prerequisites: [owning command, object or section context](start-with-a-gem.md).
