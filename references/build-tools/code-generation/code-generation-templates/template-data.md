# Code Generation Templates: Template Data

<a id="source-template-data"></a>

Exactly what a template can reach is governed entirely by the Python [template driver](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-template-drivers.md).

The table that follows enumerates the variables that get added to the Jinja environment automatically.

****

| Variable | Description |
| --- | --- |
| extra_data | Python object that holds the data the template driver's [apply_transformations](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-template-drivers.md#az-code-gen-template-drivers-templatedriver-class-methods-apply-transformations) method returned. |
| extra_str | String holding the contents of extra_data rendered as JSON. |
| json_object | Python object holding the decoded intermediate JSON once the template driver has processed it. |
| json_str | String holding the encoded intermediate JSON once the template driver has processed it. |

For details on the intermediate output, see [Intermediate JSON Data Format](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-code-gen-intermediate-json-data-format.md).

**Note**
Since Jinja ships with a deliberately limited feature set, trying to carry out elaborate data transformations inside Jinja templates yields overly tangled, generally unreadable templates. That's why we suggest doing any heavy data manipulation in the template driver before it ever reaches the Jinja template engine. For more, see [Template Drivers](../template-drivers/specifying-drivers-in-waf.md).


Prerequisites: [owning Code Generation Templates context](simple-example.md).
