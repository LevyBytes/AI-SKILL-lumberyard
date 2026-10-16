# Compressing Your Gem: Compressing Your Gem

<a id="source-compressing-your-gem"></a> <a id="source-compressing-your-gem-1"></a>

Packing a gem into a compressed bundle is how you make it shareable with other Lumberyard developers. The process is to zip up the gem directory's contents with whatever zip tool you favor, then swap the `.zip` filename extension for `.crate`. Keep the resulting `.crate` file below 4GB. Once you rename the `.zip` to `.crate`, anyone using your gem can install it simply by dragging and dropping it onto Lumberyard, which unpacks it for them.

**To compress your gem into a crate file**

1. With a file browser, navigate into the directory of your gem — for instance `lumberyard_version\dev\Gems\my_gem`.

1. Highlight everything inside that directory and zip it with your chosen zip tool.
**Note**
Leave the gem's own top-level folder out of the archive. Zip the files and folders that sit inside the *my_gem* directory, not the directory itself.
Illustration: Compressing your directory to create a gem. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems-compressing.md)).

1. Once the `.zip` exists, strip off the `.zip` extension and give it a `.crate` one instead.

That completes your gem crate — it's now ready to hand out.
