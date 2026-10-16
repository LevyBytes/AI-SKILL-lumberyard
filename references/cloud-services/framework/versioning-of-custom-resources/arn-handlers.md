# Versioning of Custom Resources: ARN Handlers, Backwards Compatibility

<a id="source-arn-handlers"></a> <a id="source-backwards-compatibility"></a>

ARN handlers, in contrast to custom resource handlers, are not version-locked. Working out an ARN is usually a straightforward operation with no need for versioning.

### Backwards Compatibility

Custom resources that were created in Lumberyard projects before 1.16 will keep using the newest version of the custom resource Lambda code for their update and delete events. To gain the safety that versioning brings, you have to delete the existing custom resource instances and create them anew.


Prerequisites: [owning command, object or section context](version-coercion.md).
