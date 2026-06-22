# Using The File Tagging System To Include Or Exclude Assets, Migrating A Game Project To The Asset Bundler, Using The Missing Dependency Scanner

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using the File Tagging System to Include or Exclude Assets; Migrating a Game Project to the Asset Bundler; Using the Missing Dependency Scanner.

## Using the File Tagging System to Include or Exclude Assets

### Using the File Tagging System to Include or Exclude Assets

Starting with Lumberyard v1.22, a file tagging system lets you include or exclude files at the various stages of processing. The system relies on file tag rules that select files matching specified patterns, and each rule has file tags attached that act as keys in file tag queries. This works through the Lumberyard FileTag API. You can author your own custom file tag rules with the Lumberyard Asset Editor. It pays off any time you need extra control over which files are kept or dropped during a processing step — as part of asset bundling, for example, it's useful for clearing out the "false positives" the **Missing Dependency Scanner** surfaces.

**Topics**
+ [Creating File Tag Rules](#creating-file-tag-rules)
+ [Using the FileTag API](#using-the-filetag-api)

### Creating File Tag Rules

Reach for the Lumberyard Asset Editor to attach custom file tag rules to either `exclude.filetag` or `include.filetag`, the choice depending on whether you're excluding or including asset files. Both `.filetag` files live in the `dev\Engine` directory. Every file tag rule has two required parts:
+ A **File Pattern** that defines which files match the rule. The supported pattern kinds are:
  + **Exact** (for example, `readme.txt`)
  + **Wildcard** (for example, `*.cfxb`)
  + **Regex** (for example, `.*/gems?/?.*/gem.json`)
+ One or more **File Tags**, used by Lumberyard or by your own code as keys pointing back at the file pattern matching this rule defines.

The **Comment** field is there for recording extra detail about a file tag rule — to document how it's used, for instance.

**Note**
A handful of file tags carry designated meanings inside Lumberyard. Various tools may insist on specific tags, such as `editoronly` and `shader`. The full roster of commonly used tags sits in the `FileTagsIndex` enum in `dev\Code\Framework\AzFramework\AzFramework\FileTag\FileTag.h`.

**How to Create a File Tag Rule**

1. From Lumberyard Editor's **Tools** menu, open the **Asset Editor**.

1. Through **File**, **Open**, pick either `exclude.filetag` or `include.filetag` out of the `Engine` directory.

1. Expand **Definition**, locate the line labeled **File Tag Map**, and press the '**+**' button to add a child element.
![[Start a new file tag rule by adding a new element to the File Tag Map.]]

1. Type the file matching pattern you want into the **New Key** field.
![[Specify the desired file matching pattern.]]

1. From the list, open your new file pattern key and pick the **File Pattern** type that fits.

1. Attach one or more **File Tags** to your new file pattern.
![[Complete the new file tag rule by selecting a File Pattern type and entering one or more File Tags.]]

1. Use **File**, **Save** to persist your new file tag rule.

### Using the FileTag API

When you'd rather code your own logic for deciding whether to include or exclude files, the C++ FileTag API is available. The example below uses the file tagging system to skip files matching the patterns tied to the `ignore` and `shader` tags.

```
   bool IsIgnored(const char* szPath)
   {
       using namespace AzFramework::FileTag;
       AZStd::vector<AZStd::string> tags{ "ignore", "shader" };

bool shouldIgnore = false;
       QueryFileTagsEventBus::EventResult(shouldIgnore, FileTagType::exclude, &QueryFileTagsEventBus::Events::Match, szPath, tags);

return shouldIgnore;
   }
```

**Note**
Notice that the example above queries the `QueryFileTagsEventBus` on the ID `FileTagType::exclude`. That implies the query draws on the file tagging rules laid out in the `exclude.filetag` file.

The FileTag API lives in the `dev\Code\Framework\AzFramework\AzFramework\FileTag` directory. There, `FileTag.h` declares the `Match` method the earlier example used. Other methods sit alongside it — `GetTags` among them — that you can build more complex logic around. You may also find the `excludeFileComponent` helper class, in `FileTagComponent.h`, worth using: this component class loads the default exclusion file for you, pins the file tag type to `FileTagType::exclude`, and connects to the `QueryFileTagsEventBus` when it activates.

## Migrating a Game Project to the Asset Bundler

### Migrating a Game Project to the Asset Bundler

Got an existing Lumberyard project and want the new Asset Bundler handling your game assets? Work through the steps below to bring your project up to date:
+ Repair missing product dependencies.
+ Produce a release build from files the Asset Bundler generates.

### Fix Missing Dependencies

The Asset Bundler counts on product dependency information being accurate and complete, so that every asset the runtime needs makes it into the asset bundle. This procedure shows you how to put new and existing Lumberyard tools to work finding and fixing missing product dependencies.

1. Pin down which product dependencies your project is missing. For projects not yet using asset bundling, the missing dependency scanner tool is well suited to flushing those gaps out.
   + [Using the Missing Dependency Scanner](asset-bundler-missing-dependency-scanner.md)
   + [Resolving Missing Assets](asset-bundler-assets-resolving.md)

1. Revise your custom asset builders so they emit product dependencies. Remember to push false positive results onto the exclusion list by way of the file tagging system.
   + [Implement the Callback for ProcessJobFunction](asset-builder-custom.md#asset-builder-custom-create-builder-class-processjob-callback)
   + [Using the File Tagging System to Include or Exclude Assets](asset-bundler-file-tagging.md)

1. Build a seed list and add your required assets to it as seeds. You can author a dependencies XML file (such as `Check Engine/Engine_Dependencies.xml`) to include optional assets or to add multiple seeds via wildcards. Reference the dependencies XML file from the seed list.
   + [What is the Amazon Lumberyard Asset Bundler?](asset-bundler-overview.md)

1. Once the missing product dependencies are added and the seed lists are built, confirm that product dependencies are emitting correctly using the Asset Validation Gem with seed mode turned on.
   + [Using the Asset Validation Gem to Verify Seeds](asset-bundler-asset-validation-gem.md)

1. Produce asset bundles using the Asset Bundler command line tools.
   + [Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md)
   + [Lumberyard Asset Bundler Command-Line Tool Reference](asset-bundler-command-line-reference.md)

1. Have the system load the bundles you created in Step 5. Then switch on bundle mode to spot any missing assets in the bundle. Ideally you'd see none, though clearing every one isn't required.
   + [Using Bundle Mode to Test Bundles](asset-bundler-bundle-mode.md)

### Create Release Build with New Asset Bundling System

Once you've generated asset bundles to ship with your game, point your release build process at the new asset bundling system. Use the instructions below to generate content — asset bundles included — for a release build.

1. Set up your game project and mark it as the active project. Head over to the starter game walkthrough ([Build and bundle assets for release in Lumberyard](asset-bundler-tutorial-release.md)) and work through Steps 1 through 4. Be sure to substitute your own game project name for "StartGame." The walkthrough's instructions are for PC builds; if your game targets another operating system such as macOS, iOS, or Android, name the correct profile in your `lmbr_waf` and `lmbr_pak_shaders` calls.

1. If your game runs on the PC operating system, you're set to create its release build. You can do that through command line calls, as laid out in Steps 5 through 6 of the starter game walkthrough. Or, write custom scripts to generate your asset bundles and make `.pak` files for your content. The samples covered in the next section are yours to customize.

1. If your game runs on any operating system other than PC, follow these steps:

1. Create a custom RC config file. You can use the file `RCJob_Generic_MakeAuxiliaryContentPC.xml` as a template and update the operating system and any OS-specific settings.

1. Create a customized batch file. You can use the file `Build_AssetBundler_AuxiliaryContent_PC.bat` as a template and update the operating system. You also must update the reference to the RC config file to point to the file that you created in the previous step.

1. Run the customized batch file to generate auxiliary data and the asset bundles.

1. Add the new bundle files to the directory `gamename_platform_paks/gamename`. You can do this manually or create custom scripts based on the samples described in the next section.

### Release Build Sample Scripts

The sample scripts below show how you can streamline and automate the basic release build chores for your game projects.
+ [`generate_bundle.py`](#asset-bundler-migrating-replace-bundles-script-generatebundle) – This script drives the Lumberyard command line calls that produce asset bundle files.
+ [`ProjectName_MakePaks.py`](#asset-bundler-migrating-replace-bundles-script-makepaks) – This script builds a folder named `gamename_pc_paks` and copies the base bundle files into the subfolder `gamename_platform_paks/gamename`.

### generate_bundle.py

```
import argparse
import subprocess
import os
import platform

class Args(object):

'''An object that returns None for any undefined properties.'''

def __init__(self, **kwargs):
        if kwargs:
            for k, v in kwargs.items():
                self.__dict__[k] = v

def __str__(self):
        return str(self.__dict__)

def __getattr__(self, name):
        if name in self.__dict__:
            return self.__dict__[name]
        else:
            return None

def generate_bundle(args):
    pak_name = args.level
    seed_list_file = 'ProjectName/SeedAssetList.seed'
    asset_list_path = os.path.join('ProjectName', 'AssetLists', pak_name + '_' + args.platform + '.assetlist')
    bundle_path = os.path.join('ProjectName', 'Bundles', pak_name + '_' + args.platform + '.pak')

if platform.system() == 'Windows':
        asset_bundler_batch = 'Bin64vc141/AssetBundlerBatch.exe'
    elif platform.system() == 'Darwin':
        asset_bundler_batch = './BinMac64/AssetBundlerBatch'

asset_lists_command = [
        asset_bundler_batch,
        'assetLists',
        '--assetListFile={0}'.format(asset_list_path),
        '--platform={0}'.format(args.platform),
        '--allowOverwrites']

if args.level:
        seed = 'levels'
        seed = os.path.join(seed, args.level, 'level.pak')
        asset_lists_command.append('--addSeed={0}'.format(seed))

if args.base:
        asset_lists_command.append('--seedListFile={0}'.format(seed_list_file))
        asset_lists_command.append('--addDefaultSeedListFiles')

if args.seedListFile:
        asset_lists_command.append('--seedListFile={0}'.format(args.seedListFile))

# Generate the asset list file
    subprocess.check_call(asset_lists_command)

# Generate the bundle file
    subprocess.check_call(
        [asset_bundler_batch,
        'bundles',
        '--assetListFile={0}'.format(asset_list_path),
        '--outputBundlePath={0}'.format(bundle_path),
        '--platform={0}'.format(args.platform),
        '--allowOverwrites'])

print("Asset list file is stored at {}".format(asset_list_path))

expected_bundle_path = os.path.join('ProjectName', 'Bundles', pak_name + '.' + args.platform + '.pak')
    if os.path.exists(expected_bundle_path):
        os.remove(expected_bundle_path)

os.rename(bundle_path, expected_bundle_path)
    print("Bundle file is stored at {}".format(expected_bundle_path))

parser = argparse.ArgumentParser()
parser.add_argument('--level', help='Specify the level name')
parser.add_argument('--platform', required=True, help='Specifies the platform that will be referenced when generating Bundles.')
parser.add_argument('--base', action='store_true', help='Specifies whether it is the base level.')
parser.add_argument('--seedListFile', help='Specifies the seed list file(s) for the level.')

parser.set_defaults(func=generate_bundle)

args = Args(**parser.parse_args().__dict__)
args.func(args)
```

### ProjectName_MakePaks.py

```
import argparse
import subprocess
import os
import sys
import shutil

def main(context, platformList):
    for platform in platformList:
        # run MakePaks batch (i.e. BuildSamplesProject_Paks_PC.bat) to make base install paks
        subprocess.check_call([context['PakScript'], context['PlatformArgFormat'].format(platform)])
        # run GenerateBundle.py script to generate a level pak
        subprocess.check_call(context['GenerateBundleCmd'] + ['--platform', platform])
        # copy the bundle from ProjectName/Bundles/levelName.<platform>.pak into Cache/ProjectName/<platform>_paks
        shutil.copyfile(os.path.join(context['BundleFolder'], 'levelName.{}.pak'.format(platform)),
            os.path.join(context["CachePath"], "{}_paks".format(platform), "projectname", 'levelName.{}.pak'.format(platform)))
```

```
dev_dir = os.path.dirname(os.path.realpath(__file__))

context = {
    'PakScript': '',
    'GenerateBundleCmd': '',
    'BundleFolder': os.path.join(dev_dir, "ProjectName", "Bundles"),
    'CachePath': os.path.join(dev_dir, "Cache", "ProjectName"),
    'PlatformArgFormat': ''
}

# Run this to make the install paks for your app
mygame_pak_script = 'ProjectName_MakePaks.{}'
python = ''

if sys.platform == 'darwin':
    context['PakScript'] = os.path.join(dev_dir, mygame_pak_script.format('sh'))
    python = 'python'
    context['PlatformArgFormat'] = '-p={}'
else:
    context['PakScript'] = os.path.join(dev_dir, mygame_pak_script.format('bat'))
    python = os.path.join(dev_dir, 'Tools', 'Python', 'python.cmd')
    context['PlatformArgFormat'] = '{}'

context['GenerateBundleCmd'] = [python, os.path.join(dev_dir, 'generate_bundle.py'), '--level', 'levelName', '--base']

parser = argparse.ArgumentParser()
parser.add_argument('--platform', help='Specifies the platform that will be referenced when generating Bundles.')
args = parser.parse_args()

print(args)
main(context, [args.platform])
```

## Using the Missing Dependency Scanner

### Using the Missing Dependency Scanner

Point the `AssetProcessorBatch.exe` tool at your files to scan them for patterns that resemble missing dependencies. To run a scan, invoke the `AssetProcessorBatch.exe` command with the `dependencyScanPattern` (or `dsp`) flag. Since the command runs a SQL query under the hood, write your search strings in SQL-compatible syntax — for instance, the wildcard character is `%`, not `*`.

The following command scans every file carrying the `.txt` extension.

```
AssetProcessorBatch.exe /dependencyScanPattern=%.txt
```

What the command scans is the **ProductName** column of the **Products** table in the asset database. Working across several passes, the scanner narrows things down so it presents only the results that are likely to be missing dependencies. It hunts for patterns — paths, asset IDs, UUIDs — that map to products already present in your game. Whatever the scan turns up gets stored in the **MissingProductDependencies** table of the asset database.

### Taking Action

When a scan of your project's assets returns results, check each one to confirm it's a real dependency.
+ Where the results are false positives, mark the files with the asset tagging system so future scans skip them safely. Files tagged `editoronly` or `shader` in the file `exclude.filetag` get passed over by the scanner. For more information about file tagging, see [Using the File Tagging System to Include or Exclude Assets](asset-bundler-file-tagging.md).
+ Where the reported dependencies really are missing, revise the builder for that asset so it emits the dependency. For more information, see the [Declare Product Dependencies](asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-declare-product-dependencies) section of the [Creating a Custom Asset Builder](asset-builder-custom.md) page.

### Example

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
![[Sample output from an asset scan in the asset database.]]

The next move is to create a schema that matches this file and output, or *emit*, the dependency.

**To create a schema to emit the dependency**

1. From Lumberyard Editor's **Tools** menu, open the **Asset Editor**.

1. Inside the **Asset Editor**, go to **File**, **New**, **XML Schema**.
![[Creating a new schema file in the Asset Editor.]]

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
![[Dependency appearing correctly in the asset database.]]

1. Run the missing dependency scanner once more, following the syntax in the example below:

```
   Bin64vc141\AssetProcessorBatch /dsp=%missingdependency.xml
   ```

1. The scanner should now come back with no results, as the following sample log entry shows:

```
   AssetProcessor: Scanning for missing dependencies: I:\p4\lyengine\branches\<project_name>\dev\Cache\<project_name>\pc\<project_name>\missingdependency.xml
   AssetProcessor: No assets remain in the build queue. Saving the catalog, and then shutting down.
   ```

### Custom Dependency Scanners

The missing dependency scanning system lets you author specialized dependency scanners of your own. To match particular data types, build a custom scanner by inheriting from `SpecializedDependencyScanner`. Implement the functions it needs, then register your scanner with the `MissingDependencyScanner` by calling `RegisterSpecializedScanner`.

To control which scanners run against which files, change the call into `MissingDependencyScanner`'s `ScanFile` so it uses a different match type or forces a specific scanner.
