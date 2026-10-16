# Using the Missing Dependency Scanner: Example

<a id="source-example"></a>

The procedures below walk you through authoring an XML file that has a missing dependency, then closing that gap by creating a new schema.

**To create a file with a missing dependency**

1. In your project, create a new XML file named `missingdependency.xml`.

1. Edit the file so it references an asset in your project. In the example below, `missingDependency` points at the game project's `project.json` file.

```
   <missingDependency path="project.json"/>
```

1. Run the missing dependency scanner — which processes assets as it goes — following the syntax in the example below. The command leans on a wildcard to keep a platform or project name out of the query.

```
   Bin64vc141\AssetProcessorBatch /dsp=%missingdependency.xml
```

The next example shows a query that drops the wildcard character. That query is scoped to the sample project and operating system environment. Swap *<project_name>* for the name of your own game project.

```
   Bin64vc141\AssetProcessorBatch /dsp=pc/<project_name>/missingdependency.xml
```

1. Watch the log output. Your UUID may differ from the one shown in the sample below.

```
   AssetProcessor: Scanning for missing dependencies: I:\p4\lyengine\branches\<project_name>\dev\Cache\<project_name>\pc\<project_name>\missingdependency.xml
   AssetProcessor: Missing dependency: String "project.json" matches asset: {B076CDDC-14DF-50F4-A5E9-7518ABB3E851}:0
```

The following image shows sample asset database output.
Illustration: Sample output from an asset scan in the asset database. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-missing-dependency-scanner.md)).

The next move is to create a schema that matches this file and output, or *emit*, the dependency.

**To create a schema to emit the dependency**

1. From Lumberyard Editor's **Tools** menu, open the **Asset Editor**.

1. Inside the **Asset Editor**, go to **File**, **New**, **XML Schema**.
Illustration: Creating a new schema file in the Asset Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-missing-dependency-scanner.md)).

1. Under **Matching** Rules, press the plus (**+**) icon to add a rule.

1. In **File Path Pattern**, type **missingdependency.xml**.

1. Under **Dependency Search Rules**, add a dependency search rule along with a search definition.

1. Under **Search Rule Structure**, **Name**, type the name **missingDependency**.

1. Under **Attributes**, add an attribute carrying the following values.

1. In **Name**, type **path**.

1. In **Expected Extension**, type **.json**.

1. In **Path Dependency Type**, pick **ProductFile**.

1. Save the file to the location `lumberyard_version\dev\Engine\Schema\missingdependency.xmlschema`.

1. Save `missingdependency.xml` once more to force it to reprocess.

1. Confirm the dependency now shows up correctly in the asset database, as the following images show:
Illustration: Dependency appearing correctly in the asset database. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-missing-dependency-scanner.md)).

1. Run the missing dependency scanner once more, following the syntax in the example below:

```
   Bin64vc141\AssetProcessorBatch /dsp=%missingdependency.xml
```

1. The scanner should now come back with no results, as the following sample log entry shows:

```
   AssetProcessor: Scanning for missing dependencies: I:\p4\lyengine\branches\<project_name>\dev\Cache\<project_name>\pc\<project_name>\missingdependency.xml
   AssetProcessor: No assets remain in the build queue. Saving the catalog, and then shutting down.
```


Prerequisites: [owning Using the Missing Dependency Scanner context](taking-action.md).
