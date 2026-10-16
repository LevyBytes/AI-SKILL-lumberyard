# Avoiding Data Loss when Serializing Component Data

<a id="source-avoiding-data-loss-when-serializing-component-data"></a> <a id="source-avoiding-data-loss-when-serializing-component-data-1"></a> <a id="source-avoiding-data-loss-and-maintaining-stability-in-lumberyard-v122-and-earlier"></a>

Several techniques exist for keeping component data intact as it is serialized. The discussion here walks through the slice data patch problems that arise alongside version converters, then collects recommendations for keeping your data safe.

### Avoiding Data Loss and Maintaining Stability in Lumberyard v1.22 and Earlier

What follows applies specifically to every Lumberyard release up to and including v1.22. It opens with the considerations to bear in mind around version converters and the steps that help you sidestep later data loss in slice data patches. After that, a two-step routine for protecting your data and keeping things stable is laid out.

**Note**
Starting with Lumberyard v1.23, the problems covered in the topics below were resolved through a new slice file format together with the NameChange and TypeChange class builders. To learn more about those class builders and the process of upgrading your slice file format, see [Versioning your Component Serialization](../versioning-your-component-serialization/overview.md).

**Topics**
+ [The Data Patching Issue](the-data-patching-issue.md)
+ [How to Avoid Data Loss](preventing-data-patch-loss.md)
