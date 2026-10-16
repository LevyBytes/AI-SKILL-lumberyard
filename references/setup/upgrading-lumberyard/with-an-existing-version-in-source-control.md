# Upgrading Lumberyard

<a id="source-upgrading-lumberyard"></a> <a id="source-upgrading-lumberyard-1"></a> <a id="source-upgrading-lumberyard-with-an-existing-version-in-source-control"></a> <a id="source-upgrading-lumberyard-without-an-existing-version-in-source-control"></a> <a id="source-upgrading-lumberyard-without-source-control"></a>

Already have a version of Lumberyard installed? You can upgrade in several ways:
+ Upgrade Lumberyard with an existing version in source control
+ Upgrade Lumberyard without an existing version in source control
+ Upgrade Lumberyard without source control

Source control is our recommendation: among other perks like revision history, it lets you tie the installed Lumberyard versions to the changes you make in your projects.

**Note**
As you weigh source control options, bear in mind that Lumberyard ships plugins and tools built for Perforce.

**Topics**
+ [Upgrading Lumberyard with an Existing Version in Source Control](with-an-existing-version-in-source-control.md)
+ [Upgrading Lumberyard without an Existing Version in Source Control](with-an-existing-version-in-source-control.md)
+ [Upgrading Lumberyard without Source Control](with-an-existing-version-in-source-control.md)
+ [Upgrading Your Game Projects](upgrading-your-game-projects.md)
+ [Files to Exclude When Upgrading Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-upgrading-excluded-files.md)

**To set up Lumberyard in source control**

1. Download and install Lumberyard. For details, see Installing Lumberyard.

1. Commit a pristine, untouched copy of Lumberyard into source control. For which file types to ignore, see Files to Exclude When Upgrading Lumberyard. For the Lumberyard directory structure, see Installing Lumberyard.

1. In source control, branch off the pristine Lumberyard branch to create a development branch.

1. Confine your changes to the new development branch.

### Upgrading Lumberyard with an Existing Version in Source Control

Before you start upgrading, commit the previous pristine Lumberyard version into source control.

**To upgrade Lumberyard with an existing version in source control**

1. In Windows Explorer, find the directory where you installed the previous pristine Lumberyard version. Empty that directory's contents to pull the files out of source control.

1. Download and install the new Lumberyard version into the now-empty directory, keeping the directory structure identical to the previous version.

1. With source control, reconcile the files in the directory against those in the pristine Lumberyard branch. In Perforce, for example, click **Actions**, **Reconcile Offline Work**.

1. Locally compile and try out the reconciled version to make sure it functions.

1. Submit the reconciled version into the pristine Lumberyard branch as Lumberyard's new version.

1. Integrate the refreshed, pristine Lumberyard branch into your development branch.

### Upgrading Lumberyard without an Existing Version in Source Control

The steps below ready your source control to upgrade Lumberyard.

**To upgrade Lumberyard without an existing version in source control**

1. Commit into source control the pristine Lumberyard version you used to create your game project.

1. Branch off the pristine Lumberyard branch to create a development branch.

1. In Windows Explorer, find the directory of the new development branch and empty its contents.

1. Copy the files from your existing game project into the empty directory.

1. With source control, reconcile the files in the development branch directory against those in source control. Accept your changes.

1. Work through the steps in Upgrading Lumberyard with an Existing Version in Source Control.

### Upgrading Lumberyard without Source Control

You can upgrade Lumberyard with no source control at all, though we advise against this approach.

**To upgrade Lumberyard without source control**

1. Download and install the newest Lumberyard version to a spot that won't overwrite any earlier versions. For details, see Installing Lumberyard.

1. Use Lumberyard Setup Assistant to install the third-party software and SDKs Lumberyard needs. For details, see Running Lumberyard Setup Assistant.

1. Configure and compile the Samples Project to put your build environment to the test.
