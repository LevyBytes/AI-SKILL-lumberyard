# AssetBundler comparisonRules: Comparison rules - `comparisonRules`, Options, Examples

<a id="source-comparison-rules---comparisonrules"></a> <a id="source-options-3"></a> <a id="source-examples-2"></a>

Generating comparison rules files is the `comparisonRules` command's job. Those files feed the [compare](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-compare) subcommand as input. A comparison rules file is a pre-built description of which operations to run and in what sequence. For more on comparison rules, see [Amazon Lumberyard Asset List Comparison Operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).

### Options

**--comparisonRulesFile**
 The comparison rules file you're generating.
*Type:* Single-value argument
*Required:* Yes

**--comparisonType**
 The comparison types to run, in the sequence given. The valid values are:
+ *0* or *delta*: Delta comparison
+ *1* or *union*: Union
+ *2* or *intersection*: Intersection
+ *3* or *complement*: Complement
+ *4* or *filePattern*: FilePattern
+ *5* or *intersectionCount*: IntersectionCount
 For more on how each of these rules acts on input files, see [Amazon Lumberyard Asset List Comparison Operations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).
 The `intersectionCount` comparison type can't share a rule list with any other comparison type.
*Type:* Multi-value argument
*Required:* Yes

**--filePatternType**
 Which style of file pattern matching to run against the supplied file patterns. The valid values are:
+ *0*: Run wildcard matching - the `*` character stands in for any number of characters
+ *1*: Run regular expression matching
*Type:* Multi-value argument. You have to supply as many `--filePatternType` parameters as there are FilePattern arguments to the `--comparisonType` argument.
*Required:* No

**--filePattern**
 The file patterns from which the roster of files compared by the matching `--comparisonType` gets built. Each pattern is read per its corresponding `--filePatternType` parameter.
*Type:* Multi-value argument. You have to supply as many `--filePattern` parameters as there are FilePattern arguments to the `--comparisonType` argument.
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing comparison rules files. Out of the box, existing files stay put.
*Type:* Flag
*Required:* No

### Examples

**Example Generate a delta and filter for XML files**
 Build a comparison rules file that runs a delta comparison and then trims the results down to XML files alone:

```
Bin64vc141\AssetBundlerBatch.exe comparisonRules --comparisonRulesFile deltaFilterXML.rules ^
     --comparisonType delta,filePattern ^
     --filePatternType 0 ^
     --filePattern "*xml"
```
