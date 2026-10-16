# Migrating a Game Project to the Asset Bundler: generate_bundle.py, generate_bundle.py complete example

<a id="source-generate_bundlepy"></a>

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

Prerequisites: [owning Migrating a Game Project to the Asset Bundler context](fix-missing-dependencies.md).
