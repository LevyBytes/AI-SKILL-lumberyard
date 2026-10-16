# Gems Commands: Gems Commands

<a id="source-gems-commands"></a> <a id="source-gems-commands-1"></a>

The commands below let you make gems and adjust how a project uses them.

**list**
Shows every gem that's installed or enabled in the named project.

```
lmbr gems list (-project project_name)
```

**disable**
Switches off the named gem in the named project. With `-disable-deps` supplied, that gem's dependencies are switched off as well.

```
lmbr gems disable project_name gem_name (-disable-deps)
```

**enable**
Switches on the named gem in the named project. A given version is used if specified; otherwise the newest installed version is.

```
lmbr gems enable project_name gem_name  (-version version)
```

**create**
Builds a gem under the name you give. Any `id` or `version` you supply is applied. Leaving out `-out-folder` means `name` is used instead.

```
lmbr gems create gem_name (-version version) (-out-folder gems\relative_folder)
```
