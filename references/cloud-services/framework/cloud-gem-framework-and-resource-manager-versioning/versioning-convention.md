# Cloud Gem Framework and Resource Manager Versioning

<a id="source-cloud-gem-framework-and-resource-manager-versioning-cloud-gem-framework-extension-object-cross-gem-communication"></a> <a id="source-overview"></a> <a id="source-cloud-gem-framework-and-resource-manager-versioning"></a> <a id="source-cloud-gem-framework-and-resource-manager-versioning-1"></a> <a id="source-versioning-convention"></a> <a id="source-multiple-versions-of-the-cloud-gem-framework-gem"></a> <a id="source-applying-framework-updates-to-a-project"></a> <a id="source-update-deployments-manually"></a> <a id="source-resource-manager-merged-into-the-cloud-gem-framework-gem"></a> <a id="source-global-project-code-directories-and-project-templates"></a>

To smooth the move of a project from one release of the Cloud Gem Framework and the **Cloud Canvas Resource Manager** to the next, Lumberyard ships a versioning system. That versioning system brings these benefits:
+ Separate versions are possible for individual cloud gems.
+ A cloud gem can declare which Lumberyard version it is compatible with.
+ Directory layouts that accommodate versioning back both the resource manager and the Cloud Gem Framework.
+ Several versions of the Cloud Gem Framework and the resource manager can be offered by Lumberyard at once.
+ Lumberyard can keep innovating while still backing gems tied to older framework releases.

The discussion here covers these shifts from an architectural angle. Step-by-step guidance for moving existing projects and gems onto versioning lives in [Updating Projects and Cloud Gems to Version 1.0.0 of the Cloud Gem Framework](../cloud-gem-framework-v1-migration/updating-existing-cloud-gem-projects.md).

### Versioning Convention

A trimmed-down form of [semantic versioning] is what Lumberyard gems follow, expressing version numbers as *major*.*minor*.*revision*. Any change that would stop earlier code from working bumps the major version in Lumberyard, including anything that breaks code or configuration sitting outside the Cloud Gem Framework's direct control.

A fresh code base in a new `\dev\Gems\CloudGemFramework\vN` directory ships with each major version change, where `N` stands for the major version number.

The code inside the `\dev\Gems\CloudGemFramework\vN` directory is swapped out by minor updates. For an unspecified stretch before they are dropped from the release, earlier major versions of the framework keep shipping alongside Lumberyard.

### Multiple Versions of the Cloud Gem Framework Gem

Several versions of the Cloud Gem Framework Gem can live side by side thanks to the reworked directory structure introduced in Cloud Gem Framework 1.0.0. The gem's implementation shifted out of the `\dev\Gems\CloudGemFramework\` directory and into the `\dev\Gems\CloudGemFramework\v<N>\` directory. The idea is that every nonbreaking change lands in the `v<Current>` directory. As soon as breaking changes arrive, a `v<Next>` directory is spun up to hold the revised implementation. Whatever sits in `v<Current>` either stays as it was or receives only nonbreaking updates. This way a gem can carry, say, distinct `gem.json` files in its `v1` and `v2` directories. That arrangement lets the gem call out different versions. Gems housed in subdirectories are supported by Lumberyard's build and project configuration tools.

**Note**
Gems may now sit outside `\Gems\<gem-name>` as far as the **Cloud Canvas Resource Manager** is concerned. The `--gem` option on the [resource-group add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-resource-group-add) `lmbr_aws resource-group add` command now accepts an optional value naming the gem directory path. That directory path may be either relative to the present working directory or a full path.

### Applying Framework Updates to a Project

Each time Lumberyard puts out a new major framework version, the choice of when to switch off the old framework version and when to switch on the new one is yours.

Replacing the framework configuration in the `CloudGemFramework\vN` directory when a minor version ships will trigger errors. Those errors show up in the console as you load your project into Lumberyard Editor.

Once the new version has been found and switched on, what comes next is bringing the project's AWS infrastructure in line with what the new framework version calls for. Whether an upgrade is required gets detected by the `lmbr_aws` tool and the Cloud Canvas Resource Manager, which read the project's current framework version from two spots: the `local-project-settings.json` file and the project's Amazon S3 configuration bucket. Should either value fail to match the framework version exactly, the command bails out with an error and does nothing.

Bring your project infrastructure up to date with the `lmbr_aws project update-framework-version` command. Whenever the `update-framework-version` command spots a framework version change, it carries out the following:

1. Runs the `before_project_framework_version_change(hook, from_version, to_version)` hook method inside plugin `update.py` modules.

1. Brings the project stack up to date.

1. Runs the `after_project_framework_version_change(hook, from_version, to_version)` hook method inside plugin `update.py` modules.

1. Writes the new framework version into the `local-project-settings.json` file and into the project configuration bucket on Amazon S3.

Only after every hook has fired successfully and all updates have finished does the project's framework version get updated.

### Update Deployments Manually

Deployment, deployment access, and resource group stacks are never touched by the `lmbr_aws project update-framework-version` command. Although the update hooks may alter resource templates, Lambda code, and other items, you have to carry out every deployment, deployment access, and resource group stack update on your own once the `project update-framework-version` command has finished.

So that custom tools can cope with old stacks, the framework version that applies to a stack is surfaced through the `FrameworkVersion` template parameter. When that parameter is absent, a tool should treat the stack as predating framework version 1.1.0.

For a major version change, Lumberyard tools (`lmbr_aws` among them) are allowed to refuse to operate on any stack not yet updated. For minor version changes, though, the tools should keep working with deployment and resource group stacks that remain un-updated.

Bring the deployment stack (along with every resource group stack under it) up to date with the `lmbr_aws` [deployment update](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-upload) command. The deployment access stack is updated with the [deployment update-access](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-update-access) command.

### Resource Manager Merged into the Cloud Gem Framework Gem

As of Lumberyard 1.10, the Cloud Gem Framework Gem absorbed the resource manager's role. To make that work and to let the resource manager be versioned, the contents of the `\dev\tools\lmbr_aws\` directory relocated to the `dev\Gems\CloudGemFramework\v<N>\ResourceManager\` directory, apart from these exceptions:
+ The `cli.py` and `gui.py` modules still sit in the `\dev\tools\lmbr_aws\` directory. The `lmbr_aws.cmd` file and the resource manager UI inside Lumberyard Editor load these modules. They figure out the current project by reading the `\dev\bootstrap.cfg` file. Next they read the project's `\dev\project_name\gems.json` file to pull the `Version` value for `CloudGemFramework`. With that, the modules hand the request off to the matching `cli.py` or `gui.py` module for the named framework version. Should no framework version be switched on, a warning that the gem needs to be enabled is shown.
+ The `RunAllTests.cmd`, `cleanup.cmd`, and the Python module files supporting them still reside in the `dev\Tools\lmbr_aws\test\` directory. The `RunAllTests.cmd` file was reworked to run tests out of the `CloudGemFramework\v<N>\` directory. With every new release, that file will be revised to cover all framework versions.

### Global Project Code Directories and Project Templates

With Cloud Gem Framework 1.0.0 (Lumberyard version 1.10), the project code directories and project templates were also reworked to back versioning.
