# Using Dynamic Content Manager: Create, populate, target, sign and upload dynamic content packages



A package can now be attached to the manifest.

Click **New Package**.

1. Give the package a name and choose its operating system or device type.
Illustration: New package name ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. The new package turns up in the right pane of **Dynamic Content Manager**. You can order the packages by column.
Illustration: New package created ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Every package lives in a `.pak` file — the archived format Lumberyard relies on for its shipped game assets. A manifest can hold one or more packages, and the same file may be assigned to several packages. That comes in handy when you've got shared files alongside OS- or device-specific files that all need to ship in a single package, or when you want to bundle items that might have assets in common.

1. Put files into the package you created by dragging them from the manifest on the left over to the package on the right. Several files can be dragged into the same `.pak` file at once.
Illustration: Add files from the manifest to the package ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Operating-system- or device-specific files may only be dragged into a package of that same OS type. Drag several files into a package whose OS type doesn't line up with theirs, and Lumberyard warns you about the mismatched files.
Illustration: Incompatible file alert ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

The icons shown in the **Packages** pane are explained below.

| Icon | Meaning |
| --- | --- |
| Orange warning triangle | A file in the package changed in the asset cache, so the package content is newer; consider uploading the package again. |
| Red circle with a slash | The package is not in the cloud, usually because it has never been uploaded. |
| Orange circular arrow | The package differs from its cloud copy because its content changed; consider uploading it again. |
| Up-to-date icon | The local package matches the cloud copy; nothing to do. |

**Notes**
   + Individual files can be removed from a package, but to guard against accidental removal you're held to one file at a time.
   + **Dynamic Content Manager** can also delete packages, yet deleting one leaves the staged packages in the cloud untouched. Clearing staged packages from the cloud requires the web-based Cloud Gem Portal that runs the service side of a cloud gem.

1. Whenever you like, you can switch which operating systems or devices the current manifest is aimed at.

1. Click the settings button and pick **Change Target Platforms**.
Illustration: Change target OSes ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. Pick the operating systems or devices you want. Leave them all unselected and every supported operating system and device gets added.
Illustration: Choose target operating systems and devices ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Once you revise the target operating systems and devices, **Dynamic Content Manager** narrows its listing to only the files and packages for the ones you chose. Files and folders can be added solely for the selected target OS or device.
Illustration: OS-specific files ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. Once you're set, click **Upload Packages**.

1. (Optional) To put a signature on your packages, check **Sign packages with security key**.
Illustration: Sign packages with security key ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1.  Haven't generated key pairs yet? Click **Next** to make a new key pair, then click **Continue**.
Illustration: Generate new keys ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

The file menu lets you generate a new key pair whenever you want, too.
Illustration: Generate a key pair from the file menu ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. With the new key pair in hand, click **Upload**. This both builds the package files on your machine and sends them up to your private staging bucket in the AWS Cloud.
Illustration: Upload ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Progress messages for the upload run along the main window's status bar.
Illustration: Upload process messages ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Which package is currently uploading is signaled by an animation in the **S3 Status** column.
Illustration: Upload process indicator ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

The packages then show up in the Cloud Gem Portal's **Dynamic Content** section, where Lumberyard tags them **Private** by default. Whenever you're ready, promote the packages to the **Public** stage so game clients can download them. For the details of that step, see [Managing Dynamic Content Packages](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-managing-packages.md).


Prerequisites: [owning Using Dynamic Content Manager context](overview.md), [coupled procedure, setup or caveats 1–70](overview.md).
