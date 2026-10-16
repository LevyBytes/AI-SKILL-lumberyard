# Updating Projects and Cloud Gems to Version 1\.0\.0 of the Cloud Gem Framework: Updating Existing Cloud Gems, Updating Lambda Code

<a id="source-updating-existing-cloud-gems"></a> <a id="source-updating-lambda-code"></a>

Bringing an older cloud gem current means editing its `gem.json` file and then either deleting its Lambda code directories or migrating its Lambda code.

**To update an existing cloud gem**

1. Within the `<gem>\gem.json` file, locate the `CloudGemFramework` entry and set `VersionConstraints` to the value below.

```
   "VersionConstraints": [ "~>1.0" ],
```

1. When `<gem>\AWS\resource-template.json` is absent or declares no AWS Lambda function resources, remove the `<gem>\AWS\lambda-function-code` directory along with any `<gem>\AWS\<lambda-name>-lambda-code` directories. Otherwise, work through the steps in [Updating Lambda Code](updating-existing-cloud-gems.md).

### Updating Lambda Code

Migrating Lambda code means rearranging your current Lambda code directories and adding `.import` files where they're called for. The reasoning behind this directory reshuffle is covered in [ Cloud Gem Framework and Resource Manager Versioning](../cloud-gem-framework-and-resource-manager-versioning/versioning-convention.md).

**To update your Lambda code**

1. Work through the steps below for each of these Lambda code directories.
   + `<project>\AWS\resource-group\<resource-group-name>\lambda-function-code`
   + `<project>\AWS\resource-group\<resource-group-name>\<lambda-name>-lambda-code`
   + `<gem>\AWS\lambda-function-code`
   + `<gem>\AWS\<lambda-name>-lambda-code`

1. Should the code directory hold the `service.py` and `errors.py` files that back service API dispatching, remove them and drop an `.import` file carrying the line below into the directory:

```
   CloudGemFramework.LambdaService
```

1. Should the code directory hold a `CloudCanvas` subdirectory, remove it. If step 2 didn't require you to create an `.import` file, add one now containing the line below:

```
   CloudGemFramework.LambdaSettings
```

If step 2 already had you create an `.import` file, append `CloudGemFramework.LambdaSettings` to it, as shown here:

```
   CloudGemFramework.LambdaService
   CloudGemFramework.LambdaSettings
```

1. Relocate everything in the code directory (the new `.import` file included, if there is one) into a `<parent-dir>\lambda-code\<lambda-name>` directory. Keep these points in mind:
   + When a single `lambda-function-code` directory held code for several Lambda functions, choose which modules belong in the subdirectory under `lambda-code` and put them there.
   + When some code is shared across multiple Lambda functions, place it in a `<parent-dir>\common-code\<import-name>` directory. Use an `.import` file so that code rides along with the rest of the Lambda code at upload time.

Further detail on these changes lives in [ Cloud Gem Framework and Resource Manager Versioning](../cloud-gem-framework-and-resource-manager-versioning/versioning-convention.md).


Prerequisites: [owning command, object or section context](updating-existing-cloud-gem-projects.md).
