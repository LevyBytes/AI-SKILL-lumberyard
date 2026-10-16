# Process custom assets with Python Asset Builder

<a id="source-process-custom-assets-with-python-asset-builder"></a> <a id="source-process-custom-assets-with-python-asset-builder-1"></a> <a id="source-python-asset-builder-terms"></a> <a id="source-writing-a-python-asset-builder"></a>

Python Asset Builder lets you author Python scripts to process custom assets — those produced by content creation applications such as Maya, Houdini, or any other tool whose file format you know.

Using Python Asset Builder requires that you enable the [Python Asset Builder gem](python-asset-builder-gem.md).

### Python Asset Builder terms

For a Python Asset Builder, both the input and output files are assets of one kind or another. The terms below are used throughout this documentation to tell the input and output of **Python Asset Builder** apart.

**Source asset file**
An input asset file — say, one produced by a content creation tool — that **Asset Processor** consumes, yielding source dependencies, build dependencies, and a *product asset file*.

**Product asset file**
An output asset file that Python Asset Builder generates and that a game launcher or Lumberyard Editor can then consume.

### Writing a Python Asset Builder

Building a Python Asset Builder takes four steps:
+ [Create or modify a bootstrap script](../../scripting/lua/create-or-modify-a-bootstrap-script.md) - Place a new Python Asset Builder script at a bootstrap location.
+ [Register a Python Asset Builder](register-a-python-asset-builder.md) - Add logic to the Python Asset Builder that registers an asset builder pattern along with handlers for creating and processing jobs.
+ [Create jobs with Python Asset Builder](create-jobs-with-python-asset-builder/create-jobs-request.md) - Write logic in the `CreateJobs` callback method that returns the job description for processing source asset files.
+ [Process job with Python Asset Builder](process-job-with-python-asset-builder/process-job-request.md) - Write logic for `ProcessJob` that generates product asset files and dependencies.
