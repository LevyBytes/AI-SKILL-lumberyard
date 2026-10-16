# Remote Shader Compiler: [ After ]

<a id="source--after-"></a>

```
    # <DefaultProperties
   
       p="pc"
       game="samplesproject"
       src="cache\${game}\server"
       trg="${game}_server_paks"
       />
```

------

1. Save the file.

1. Now, when you run `RC.exe`, you can hand the job to the new `xml` file.
**Example**

```
   rc.exe /job=path\to\RCJob_Generic_MakePaks_Server.xml /p=pc /game=my_game /trg=BinTemp\server_paks
```


Prerequisites: [owning Remote Shader Compiler context](running-the-remote-shader-compiler.md).
