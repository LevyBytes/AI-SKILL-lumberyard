# PythonAssetBuilderRequestBus: PythonAssetBuilderRequestBus, AssetBuilderPattern, AssetBuilderDesc

<a id="source-pythonassetbuilderrequestbus"></a> <a id="source-assetbuilderpattern"></a> <a id="source-assetbuilderdesc"></a>

Acting as a singleton EBus, the PythonAssetBuilderRequestBus exposes the methods that turn on Python asset builders.

**azlmbr.asset.builder.PythonAssetBuilderRequestBus**

```
# Registers an asset builder using a builder descriptor.
# input: azlmbr.asset.builder.AssetBuilderDesc
# output: Outcome_bool
'RegisterAssetBuilder'
  
# Fetches the current executable folder.
# input: N/A
# output: Outcome_string
'GetExecutableFolder'
```

### AssetBuilderPattern

A structure named AssetBuilderPattern spells out which kind of pattern the system applies when watching for source asset files.

**azlmbr.asset.builder.AssetBuilderPattern**

```
class azlmbr.asset.builder.AssetBuilderPattern
 - type (azlmbr.asset.builder.AssetBuilderPattern Type) How to use the pattern to watch source assets
 - pattern (str) The file path pattern to use
```

**AssetBuilderPattern Type**

Two pattern types exist — *Wildcard* and *Regex* — and the choice tells the asset builder registration how the *pattern* field ought to be interpreted.

```
# The pattern is a file wildcard pattern (glob).
azlmbr.asset.builder.AssetBuilderPattern_Wildcard
  
# The pattern is a regular expression pattern.
azlmbr.asset.builder.AssetBuilderPattern_Regex
```

### AssetBuilderDesc

Through `AssetBuilderDesc`, you give **Asset Processor** the description it needs to fire callbacks for the *create jobs* event and the *process job* events whenever the patterns you register turn up in the source asset watching system.

A human-readable label lives in the *name* field, and it is what lets you trace how a given product asset was built.

Bump the *version* field whenever every source asset belonging to this builder ought to run through again — for instance, after you redefine what the product asset contains.

Provide `busId` as a `azlmbr.math.Uuid`, which you can generate just once via Python or another tool. Visual Studio's GUID tool works, or you can reach for Python 3:

**Create a UUID with Python 3**

```
> python
>>> import uuid
>>> uuid.uuid4()
UUID('639f403e-1b7e-4cfe-a250-90e6767247cb')
```

**azlmbr.asset.builder.AssetBuilderDesc**

```
class azlmbr.asset.builder.AssetBuilderDesc
 - busId (azlmbr.math.Uuid) The builder unique ID
 - name (str) The name of the Builder
 - patterns (list of AssetBuilderPattern) The collection of file patterns that the builder will use to determine if a file will be processed by that builder
 - version (number) Changing this version number will cause all your assets to be re-submitted to the builder for job creation and rebuilding
```
