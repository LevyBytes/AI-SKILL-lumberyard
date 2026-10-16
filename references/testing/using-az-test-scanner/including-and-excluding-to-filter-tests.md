# Using AZ Test Scanner: Including and excluding to filter tests

<a id="source-including-and-excluding-to-filter-tests"></a>

To screen out libraries and executables you have no interest in testing, the test scanner accepts include and exclude files. Without any filtering, every discovered test is run. Note that an excluded module is never tested, even when it also appears on the inclusion list.

Each list — include or exclude — is a new line-delimited text file describing which modules to scan. Because every line is read as a regular expression for matching, filtering modules with similar names or a shared directory is straightforward. An example file follows:

```
# List files directly (remember to escape backslashes in regex)
CrySystem.dll
rc\\ResourceCompilerPC.dll

# Match similar modules using regex (include all gem libraries)
Gem\..*\.dll

# Match all in a subdirectory using regex
EditorPlugins\\.*
```

The example below shows how to run the scanner with text files:

```
lmbr_test.cmd scan --dir Bin64vc141.Test --whitelist-file my_include_list.txt --blacklist-file my_exclude_list.txt
```

There is no cap on how many inclusion and exclusion lists you provide; the patterns from all of them merge into a single set. For instance:

```
lmbr_test.cmd scan --dir Bin64vc141.Test --whitelist-file include1.txt --whitelist-file include2.txt
```

For a standing include list, make a text file named `lmbr_test_whitelist.txt` and drop it in the build's root directory — the same place that holds `lmbr_test.cmd`. The matching default exclude list goes by `lmbr_test_blacklist.txt`. A default exclude list ships with the build already, covering known libraries that need no scanning.

Prerequisites: [owning section or bus context](creating-unit-and-integration-test-builds.md).
