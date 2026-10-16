# Resource Type Specification

<a id="source-resource-type-specification-versioning-of-custom-resources-running-aws-api-jobs-using-the-cloud-gem-framework"></a> <a id="source-overview"></a> <a id="source-resource-type-specification"></a> <a id="source-resource-type-specification-1"></a>

You declare resource types within a Cloud Canvas `project-template.json` file. For the types Cloud Canvas supports natively, that file sits at `Gems\CloudGemFramework\version\AWS\project-template.json`, where the existing resource carries the name `CoreResourceTypes`.

**Note**
This file isn't meant for you to touch. Nothing stops you from editing it to add new types or even alter support for existing ones. However, anyone you share your gem with won't receive or be able to use those changes.

For the new types you intend to add support for in your gem, the template file is located at `lumberyard_version\dev\Gems\gem_name\AWS\project_template.json`.

Within the template, resources are declared as follows:
