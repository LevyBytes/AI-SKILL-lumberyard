# Using Bundle Mode to Test Bundles

<a id="source-using-bundle-mode-to-test-bundles"></a> <a id="source-using-bundle-mode-to-test-bundles-1"></a> <a id="source-enabling-bundle-mode"></a> <a id="source-log-file-entries"></a> <a id="source-setting-the-console-variable"></a> <a id="source-bundle-mode-commands"></a>

Bundle mode is a workflow that has asset loading favor bundles ahead of loose cache assets. After the seed lists for packaging your game are built, bundle mode plus the `sys_report_files_not_found_in_paks` console variable let you put your packaging rules to the test. With bundle mode you can load and report on problems across all the bundles (the game `.pak` files) from a location you name, no release build required.

Working with bundle mode breaks into two main jobs:
+ Switching on missing-asset reporting for assets that aren't in bundles. This is what flips on "bundle mode".
+ Mounting and loading your game's bundles.

Once reporting is on, the `sys_report_files_not_found_in_paks` console variable speaks up whenever an asset loads that lives in none of your bundles. By loading bundles selectively and running `sys_report_files_not_found_in_paks`, you can pin down which assets still need to go into your bundles.

### Enabling Bundle Mode

Turn bundle mode on by giving the `sys_report_files_not_found_in_paks` console variable a value of `1`,`2`, or `3`. With a value of `1`, missing files are written as log entries and no warning messages are raised.

The list that follows shows the valid arguments for the `sys_report_files_not_found_in_paks` console variable.

```
0 = Disabled 
1 = Log 
2 = Warning 
3 = Error
<Every other value> = Error
```

### Log File Entries

Each missing file is logged with an entry along these lines:

```
Missing from bundle: @assets@\levels\milestone2\auto_resourcelist.txt
```

Run the `sys_report_files_not_found_in_paks` console variable with the launcher and the error messages land in a log file under your cache user directory. On a PC, that's at `lumberyard_version\dev\Cache\project_name\pc\user\log\logs\pakmissingassets.log`.

### Setting the Console Variable

Switching the console variable on ahead of starting the editor or launcher guarantees that every missing asset gets reported. To keep the console variable on whenever you run the editor or launcher, edit these files:

Editor: `lumberyard_version\dev\editor.cfg`

Runtime: `lumberyard_version\dev\project_name\autoexec.cfg`

You can also flip the console variable on at runtime through the console (**~**) or the remote console. For the remote console, see [Universal Remote Console](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-remote-console.md).

### Bundle Mode Commands

Two commands come with bundle mode:
+ **loadbundles** *<bundle_directory>* *&lt;extension&gt;* – Pulls every bundle from the directory you name into the game. Pass no arguments and the directory falls back to `Bundles` with the extension `.pak`.

Say you run the Starter Game project and type `loadbundles` bare: Lumberyard then loads every source file carrying the `.pak` extension out of the `lumberyard_version\dev\StarterGame\Bundles` directory.
+ **unloadbundles** – Drops any bundle that `loadbundles` brought in.
