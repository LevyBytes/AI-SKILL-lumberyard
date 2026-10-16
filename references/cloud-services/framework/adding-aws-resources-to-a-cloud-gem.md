# Adding AWS Resources to a Cloud Gem: Adding AWS Resources to a Cloud Gem

<a id="source-adding-aws-resources-to-a-cloud-gem"></a> <a id="source-adding-aws-resources-to-a-cloud-gem-1"></a>

You can run Cloud Canvas cloud gems straight away, without ever touching the code or the [Cloud Gem Framework](../cloud-gems-overview.md) underneath them. Even so, you may want to tweak existing cloud gems or author your own, perhaps to hand out to others. In that case you might have to support extra AWS CloudFormation types past the ones Cloud Canvas covers natively. This topic explains how.

Each Cloud Canvas gem ships AWS CloudFormation templates declaring the AWS resources the gem needs. AWS CloudFormation templates accept AWS resource types, which carry the `AWS::` prefix. They also accept `AWS::CloudFormation::CustomResource` custom resource types, along with any type prefixed `Custom::`.

A cloud gem's template file lives at `lumberyard_version\dev\Gems\gem_name\AWS\resource_template.json`. That `resource_template.json` file is a Cloud Canvas-specific flavor of an AWS CloudFormation template that adds metadata particular to Cloud Canvas.

Although AWS CloudFormation templates cover a broad catalog of AWS resource types, Cloud Canvas gem templates work with a narrower set. When building a Cloud Canvas gem, your options are:
+ Use one of the subset of `AWS::`-namespace types that Cloud Canvas supports directly (nothing extra required).
+ Add support for `AWS::` types that Cloud Canvas doesn't yet support.
+ Add your own `Custom::*` resource types that run custom Lambda function code whenever instances of that type are created, modified, or deleted.

Custom resources offer a solid path for wiring in your in-house services and for getting at AWS services that aren't supported directly.

**Topics**
+ [Resource Type Specification](resource-type-specification/overview.md)
+ [Adding Support for New AWS:: and Custom:: Types](adding-support-for-new-aws-and-custom-types.md)
+ [Versioning of Custom Resources](versioning-of-custom-resources/version-coercion.md)
