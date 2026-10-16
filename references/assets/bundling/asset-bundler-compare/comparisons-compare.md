# AssetBundler compare: Comparisons - `compare`, Options

<a id="source-comparisons---compare"></a> <a id="source-options-4"></a>

The `compare` command takes asset lists in pairs as input, runs a comparison operation, and writes the result out as a new asset list. For the details of comparison operations, see [Amazon Lumberyard Asset List Comparison Operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).

### Options

**--comparisonRulesFile**
 The comparison rules file the rules load from. Comparisons drawn from the rules file run ahead of any comparisons passed as arguments, in the order the rules file was built with.
*Type:* Single-value argument
*Required:* No

**--comparisonType**
The comparison types applied to the input files. The first `--comparisonType` parameter goes against the first arguments of `--firstAssetListFile` and `--secondAssetListFile`, the second comparison against the second parameters of those arguments, and onward.
 The valid values are:
+ *0* or *delta*: Delta comparison
+ *1* or *union*: Union
+ *2* or *intersection*: Intersection
+ *3* or *complement*: Complement
+ *4* or *filePattern*: FilePattern
+ *5* or *intersectionCount*: IntersectionCount
 For more on how each of these rules acts on input files, see [Amazon Lumberyard Asset List Comparison Operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).
 The `intersectionCount` comparison type can't pair with any other comparison type.
*Type:* Multi-value argument
*Required:* Yes

**--filePatternType**
 Which style of file pattern matching to run against the supplied file patterns. This argument's valid values are:
+ *0*: Run wildcard matching - the `*` character stands in for any number of characters
+ *1*: Run regular expression matching
*Type:* Multi-value argument. You have to supply as many `--filePatternType` parameters as there are `FilePattern` comparison arguments to the `--comparisonType` argument.
*Required:* No

**--filePattern**
 The file patterns used to match asset file paths drawn from the inputs. Each pattern is read per its corresponding `--filePatternType` parameter. The first pattern goes with the first `FilePattern` comparison type that turns up, the second with the second, and onward.
*Type:* Multi-value argument. You have to supply as many `--filePattern` parameters as there are `FilePattern` comparison arguments to the `--comparisonType` argument.
*Required:* No

**--firstAssetListFile**
 The files serving as the first input set for comparison.
*Type:* Multi-value argument. You have to supply as many `--firstAssetListFile` parameters as there are arguments to the `--comparisonType` argument.
*Required:* No

**--secondAssetListFile**
 The files serving as the second input set for comparisons that call for a second input file. The `FilePattern` and `IntersectionCount` comparison types don't draw on this argument.
*Type:* Multi-value argument. You have to supply as many `--secondAssetListFile` parameters as there are non-`FilePattern` arguments to the `--comparisonType` argument.
*Required:* No

**--output**
 The output files holding the result of each comparison that runs. An output file may be a file or a variable handed over from another comparison. A variable opens with the `$` character. For more on variables, see [Amazon Lumberyard Asset List Comparison Operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).
*Type:* Multi-value argument. You have to supply as many `--output` parameters as there are parameters to the `--comparisonType` argument.
*Required:* No

**--print**
 What this argument does shifts depending on whether it arrives as a flag or with a parameter list.
+ **Flag (no arguments)**: Writes out, to the console, whatever the comparison finally produced.
+  **With arguments**: Once every comparison wraps up, sends the contents of each argument to the console. Those arguments may be files or variables.
*Type:* Multi-value argument or flag
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing output files. Out of the box, existing files stay put.
*Type:* Flag
*Required:* No
