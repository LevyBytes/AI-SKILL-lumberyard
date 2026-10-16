# Creating Custom Script Canvas Nodes in a Gem

<a id="source-creating-custom-script-canvas-nodes-in-a-gem-implementing-node-behavior-node-contracts-node-libraries-"></a> <a id="source-overview"></a> <a id="source-creating-custom-script-canvas-nodes-in-a-gem"></a> <a id="source-creating-custom-script-canvas-nodes-in-a-gem-1"></a>

For a gem to support custom Script Canvas nodes, you have to point it at a Script Canvas dependency and then set up Waf. The walkthrough that follows uses the Starting Point Input Gem to illustrate.

**To create a Script Canvas dependency for a gem**

1. Open the gem's `gem.json` file. (You can reference the source at `\dev\Gems\StartingPointInput\gem.json`.)

```
   {
       "Dependencies": [
           {
               "Uuid": "59b1b2acc1974aae9f18faddcaddac5b",
               "VersionConstraints": [
                   "~>0.1"
               ],
               "_comment": "InputManagementFramework"
           },
           {
               "Uuid" : "869a0d0ec11a45c299917d45c81555e6",
               "VersionConstraints" : [">=0.1.0"],
               "_comment" : "ScriptCanvas"
           }
       ], 
   
       "GemFormatVersion": 3,
       "Uuid": "09f4bedeee614358bc36788e77f97e51",
       "Name": "StartingPointInput",
       "Version": "0.1.0",
       "LinkType": "Dynamic",
       "EditorModule": true,
       "DisplayName": "Starting Point Input",
       "Tags": ["Input","Starting Point"],
       "Summary": "The Starting Point Input Gem works with the Input Management Framework Gem to interpret raw input and convert it to input events such as pressed, released, and held.",
       "IconPath": "preview.png"
   }
```

1. Within the `Dependencies` key near the top of the file, insert the Script Canvas entry shown here:

```
           {
               "Uuid" : "869a0d0ec11a45c299917d45c81555e6",
               "VersionConstraints" : [">=0.1.0"],
               "_comment" : "ScriptCanvas"
           }
```
**Note**
For this dependency to work, the Script Canvas Gem has to be turned on in the Project Configurator whenever your gem is turned on.

1. Set up Waf so it can locate the path to the `AzCodeGeneration` driver. The Starting Point Input Gem's `.wscript` file is a good model to copy.

The complete `.wscript` file is reproduced below, with the individual substeps explained afterward.
