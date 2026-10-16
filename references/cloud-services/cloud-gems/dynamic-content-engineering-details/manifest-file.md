# Dynamic Content Engineering Details: Dynamic Content Engineering Details, Manifest File

<a id="source-dynamic-content-engineering-details"></a> <a id="source-dynamic-content-engineering-details-1"></a> <a id="source-manifest-file"></a>

This page digs into the programmatic side of how dynamic content gets updated, covering manifest file details, Dynamic Content Cloud Gem EBus events, and the gem's service API. To read about the `lmbr_aws` CLI extensions the Dynamic Content Cloud Gem turns on, see [Using the Dynamic Content Command Line](../using-the-dynamic-content-command-line/lmbr-aws-extensions.md).

### Manifest File

By default, your Lumberyard install keeps the manifest file at `<GameFolder>/AWS/DynamicContent/DynamicContentManifest.json`.

A small sample manifest for the `SamplesProject` `DontDie` sample follows.

```
"Files": [
{
"hash": "3bebdb5bdb8cff74642e5f7f3dc4e900", 
"outputRoot": "@user@", 
"bucketPrefix": "static-data", 
"keyName": "gameproperties.csv", 
"cacheRoot": "@assets@", 
"platformType": "", 
"localFolder": "staticdata/csv"
}
]
```

The properties carried in the manifest file are laid out in the table below.

****

| Property | Description |
| --- | --- |
| hash | MD5 hash of the file. |
| outputRoot | Base output directory. |
| bucketPrefix | Prefix inside the bucket for the file |
| keyName | Name of the file key in the bucket, which will be appended to the beginning of the hash. The final key name has the format bucketPrefix/keyName. |
| cacheRoot | Root directory to search for copies of the outdated file asset. |
| platformType | Windows (pc), macOS (osx_gl), or Linux (linux). An empty value specifies all operating systems. |
| localFolder | Directory to write locally within the outputRoot. The full output has the format outputRoot/localFolder/keyName. |
