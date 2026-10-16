# Files to Exclude When Upgrading Lumberyard: Files to Exclude When Upgrading Lumberyard

<a id="source-files-to-exclude-when-upgrading-lumberyard"></a> <a id="source-files-to-exclude-when-upgrading-lumberyard-1"></a>

As you bring Lumberyard into source control, a number of files are worth leaving out because they're generated, temporary, or programming-specific.

File types and folders to exclude across the whole repository
+ `*.ilk`
+ `*.suo`
+ `*.user`
+ `*.o`
+ `*.temp`
+ `*.bootstrap.digests`
+ `*.log`
+ `*.exp`
+ `*.vssettings`
+ `*.exportlog`
+ `*.mayaSwatches`
+ `*.ma.swatches`
+ `*.dds`
+ `*.bak`
+ `*.bak2`
+ `*.options`
+ `*.pyc`
+ `*.db`
+ `Solutions`
+ `BinTemp`
+ `Cache`

File types and folders to exclude in the `\dev\Code` directory.
+ `SDKs`

File types and folders to exclude in each game folder (SamplesProject, MultiplayerProject, and so on).
+ Compiled assets
  + `*.dds`
  + `*.caf`
  + `*.$animsettings`
+ Editor backup files – `*.bak*`
+ Pak files exported from level files in the editor – `*.pak`
