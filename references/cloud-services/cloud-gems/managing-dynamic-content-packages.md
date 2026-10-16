# Managing Dynamic Content Packages

<a id="source-managing-dynamic-content-packages"></a> <a id="source-managing-dynamic-content-packages-1"></a> <a id="source-prerequisites"></a> <a id="source-dynamic-content-package-stages"></a> <a id="source-package-nesting"></a> <a id="source-editing-packages"></a> <a id="source-deleting-packages"></a> <a id="source-displaying-package-metadata"></a>

With the Dynamic Content Cloud Gem, refreshing the content your customers see becomes straightforward. Once a title has shipped, you can push fresh content without going through an app resubmission or the usual patching routine. The gem gives you a framework for bundling stale assets into manifests. Related assets can be collected together into `.pak` files (which are `.zip` files), and you then deliver those files to players on whatever schedule or rules suit you.

### Prerequisites

The following conditions must be in place before you work with the Dynamic Content Cloud Gem:
+ Your Lumberyard Editor project needs the Dynamic Content Cloud Gem turned on (in the Project Configurator, choose **Cloud Gem Dynamic Content**).
+ A project stack must already exist in [Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md).
+ A deployment stack must already exist in Cloud Canvas Resource Manager.
+ The dynamic content packages holding your updates must already be built. See [Using Dynamic Content Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md) for the details.
+ The Cloud Gem Portal must be open. Within Lumberyard Editor, click **AWS**, **Open Cloud Gem Portal**.

**To view packages in the Dynamic Content Gem Portal**

1. From the Cloud Gem Portal welcome screen, choose either **Cloud Gems** or **View all Cloud Gems**.

1. Within the list of active cloud gems, hover over the Dynamic Content Gem's thumbnail.

The thumbnail reports how many files the gem holds along with the cloud API's state (either **Online** or **Offline**). That online indicator is driven by an API Gateway request made to the Dynamic Content Cloud Gem.

1. Select the thumbnail. Allow a few seconds for the dynamic content to render while the AWS resources finish loading.

Once loaded, the page lists every package (the `.pak` files) you previously added through **Dynamic Content Manager**.

### Dynamic Content Package Stages

Distinct deployment stacks let you manage separate release workflows. To support that, the Dynamic Content Cloud Gem presently recognizes the publishing stages below.
+ **Private** – The game client never pulls these packages down. Whenever you push fresh or modified content up to the cloud through **Dynamic Content Manager**, both your packages and the manifest land in the **Private** stage first. That gives you control over exactly when and how releases reach your customers.
+ **Scheduled** – The game client downloads these packages only when a set date and time condition is met.
+ **Public** – Anyone using the deployment can obtain these packages.

These stages give you one more safeguard against accidentally shipping dynamic content to your players.

### Package Nesting

Manifest and package entries appear within each stage. The nesting of packages follows whatever hierarchy you set up at creation time. The example below shows two root-level manifest packages marked in yellow, each carrying a single child asset package marked in gold.

The icons beside each package name indicate which actions you can take on that package.

****

| Icon | Description |
| --- | --- |
|  | Root level packages can be edited or deleted. |
|  | Child packages can only be deleted. |

### Editing Packages

Dragging a root-level package from one stage and dropping it onto another is what kicks off an edit.

Once you begin editing a package, its **Transition**, **Scheduling**, and **Package Children** become adjustable, as shown in the image that follows.
+ **Transition** – Pick the destination stage the package should move into.
+ **Scheduling** – Mark packages as `scheduled` or `indefinite`. A package in the public stage cannot carry a date and is always indefinite.
+ **Package Children** – Choose which of the root package's children should travel along with this transition.

Every child accompanies the root package by default. Clearing a child's selection leaves it orphaned in its current stage, where the game client can no longer see it.

### Deleting Packages

When a root package is removed, its children turn into orphans that the game client can no longer see. For that reason, deleting a package brings up the confirmation prompt below.

### Displaying Package Metadata

Clicking the area beside a package name displays that package's metadata. The metadata then shows up along the bottom edge of the browser.
