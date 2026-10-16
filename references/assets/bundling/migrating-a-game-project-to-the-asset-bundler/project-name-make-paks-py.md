# Migrating a Game Project to the Asset Bundler: generate_bundle.py following context, ProjectName_MakePaks.py

<a id="source-projectname_makepakspy"></a>

```python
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
parser.add_argument('--platform', required=True, help='Specifies the platform that will be referenced when generating Bundles.')
args = parser.parse_args()

print(args)
main(context, [args.platform])
```


Prerequisites: [owning Migrating a Game Project to the Asset Bundler context](fix-missing-dependencies.md).
