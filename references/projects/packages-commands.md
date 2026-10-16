# Packages Commands: Packages Commands, Projects Commands, Thirdpartysdks Commands, Load Definition File ..., Overview, Packages Commands

<a id="source-packages-commands-projects-commands-thirdpartysdks-commands-load-definition-file-"></a> <a id="source-overview"></a> <a id="source-packages-commands"></a> <a id="source-packages-commands-1"></a>

Using the `packages` commands requires that your workspace be set up first. Do that by running Lumberyard Setup Assistant and stepping through every part of the setup process.

The `packages` module pulls third party packages down from S3.

The `packages` module depends on the `Engines` module.

Run the command below to download a resource package from S3.

**download**

```
lmbr packages download [name] [version] [platform] [uri] [destination] (-help)
  
- [name] (positional argument): The name of the package you want to download.
- [version] (positional argument): the version of the package you want to download.
- [platform] (positional argument): The platform of the package you want to download.
- [uri] (positional argument): Where to look for package on remote file system.
- [destination] (positional argument): Where to unpack the package.
- (-help): Print help describing available commands/options.
```
